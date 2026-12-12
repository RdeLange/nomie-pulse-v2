<script lang="ts">
  import { startSnapshots } from './snapshot';
  import { onMount } from 'svelte';
  import { dayKey, addDays, checkinOn, averageEnergy, checkinStreak, energySeries, parseEnergy, type Checkin } from './logic';
  import { t, setLanguage, currentLanguage } from './i18n/index.svelte';
  import { paletteFrom, glassFrom, tintTextFrom, type Palette, type Glass } from './palette';
  import { offerTracker } from './tracker-offer';
  import { onPrefsChange } from './prefs-live';

  // Pulse uses several plugin functions. Each one is declared in `uses`, which the app checks.
  const USES = [
    'onLaunch', 'onNote', 'createNote', 'openNoteEditor', 'searchNotes', 'selectTrackables', 'getTrackable',
    'getTrackableUsage', 'getTrackableInput', 'openTrackableEditor', 'getLocation', 'prompt', 'alert', 'confirm',
    'getStorageItem', 'setStorageItem',
  ];

  type Tracked = { tag: string; name: string; emoji: string; values: number[] };

  let plugin: any;
  let view = $state<'modal' | 'widget'>('modal');
  let palette = $state<Palette>(paletteFrom(undefined));
  let glass = $state<Glass>(glassFrom(undefined));
  let tintText = $state(tintTextFrom(undefined));
  let scale = $state(1);
  let ready = $state(false);
  let today = $state(new Date());
  let checkins = $state<Checkin[]>([]);
  let trackers = $state<Tracked[]>([]);
  let gratitudeCount = $state(0);
  let shareLocation = $state(false);
  let lastAlertDay = $state<string | null>(null);
  let busy = $state(false);
  let message = $state('');

  const todayCheckin = $derived(checkinOn(checkins, today));
  const average = $derived(averageEnergy(checkins, today, 7));
  const streak = $derived(checkinStreak(checkins, today));
  const series = $derived(energySeries(checkins, today, 7));

  const applyNomieValues = () => {
    if (!plugin?.prefs) return;
    palette = paletteFrom(plugin.prefs);
    setLanguage(plugin.prefs?.language);
    glass = glassFrom(plugin.prefs);
    tintText = tintTextFrom(plugin.prefs);
    scale = plugin.prefs.fontScale || 1;
  };

  const saveAll = () =>
    plugin.storage.setItem('pulse', {
      checkins: $state.snapshot(checkins).slice(-400),
      trackerTags: trackers.map((tr) => tr.tag),
      shareLocation,
      lastAlertDay,
    });

  // Loads the chosen trackers from Nomie: their names, their last seven days.
  // The replies wrap the data: { trackable } and { usage }.
  const refreshTrackers = async () => {
    const loaded: Tracked[] = [];
    for (const tr of trackers) {
      const info = ((await plugin.getTrackable(tr.tag)) || {}).trackable || {};
      const usage = ((await plugin.getTrackableUsage({ tag: tr.tag, daysBack: 6, groupByDay: true })) || {}).usage || {};
      loaded.push({
        tag: tr.tag,
        name: info.tracker?.label || tr.tag,
        emoji: info.tracker?.emoji || '•',
        values: usage.values || [],
      });
    }
    trackers = loaded;
  };

  const refreshGratitude = async () => {
    const found = await plugin.searchNotes('#gratitude', new Date(), 7).catch(() => []);
    gratitudeCount = Array.isArray(found) ? found.length : 0;
  };

  const refresh = async () => {
    if (!plugin || !ready) return;
    today = new Date();
    await Promise.all([refreshTrackers(), refreshGratitude()]);
  };

  const load = async () => {
    await plugin.storage.init();
    const saved = plugin.storage.getItem('pulse') || {};
    checkins = saved.checkins || [];
    shareLocation = !!saved.shareLocation;
    lastAlertDay = saved.lastAlertDay || null;
    trackers = (saved.trackerTags || []).map((tag: string) => ({ tag, name: tag, emoji: '•', values: [] }));
    ready = true;
    today = new Date();
  };

  // Writes the check-in into the timeline, with the energy as the score
  const checkIn = async () => {
    if (busy) return;
    busy = true;
    try {
      const answer = await plugin.prompt(t('promptTitle'), t('promptBody'), 'number');
      const energy = parseEnergy(answer && typeof answer === 'object' ? answer.value : answer);
      if (!energy) {
        message = t('enterNumber');
        return;
      }
      const note: any = { note: `Energy ${energy}/10 #pulse`, score: energy, end: new Date() };
      if (shareLocation) {
        const where = await plugin.getLocation().catch(() => null);
        if (where) {
          note.lat = where.lat ?? where.latitude;
          note.lng = where.lng ?? where.longitude;
        }
      }
      plugin.createNote(note);
      checkins = [...checkins, { day: dayKey(new Date()), energy, at: Date.now() }];
      await saveAll();
      message = t('checkedInMsg');
      await refresh();
    } finally {
      busy = false;
    }
  };

  const pickTrackers = async () => {
    const picked = await plugin.selectTrackables('tracker', true);
    trackers = (picked || []).map((tr: any) => ({ tag: tr.tag || tr.id || tr.name, name: tr.name || tr.tag, emoji: tr.emoji || '•', values: [] }));
    await saveAll();
    await refresh();
  };

  const openTracker = async (tag: string) => {
    const reply = await plugin.getTrackable(tag);
    if (reply?.trackable) plugin.openTrackableEditor(reply.trackable);
  };

  const reflect = () => plugin.openNoteEditor(`Pulse reflection (${dayKey(new Date())}): What gave me energy today?\n`);

  const toggleLocation = async () => {
    shareLocation = !shareLocation;
    await saveAll();
  };

  const resetAll = async () => {
    const sure = await plugin.confirm(t('resetQ'), t('resetBody'));
    if (!sure) return;
    checkins = [];
    trackers = [];
    lastAlertDay = null;
    await saveAll();
    message = t('resetDone');
  };

  // On launch, once a day, Pulse asks for the check-in if none was made yet
  const launchCheck = async () => {
    if (!ready) await load();
    const todayKey = dayKey(new Date());
    if (!checkinOn(checkins, new Date()) && lastAlertDay !== todayKey) {
      lastAlertDay = todayKey;
      await saveAll();
      plugin.alert(t('alertTitle'), t('alertBody'));
    }
  };

  onMount(() => {
    plugin = new NomiePlugin({
      name: 'Nomie Pulse',
      emoji: '💗',
      description: 'Your daily pulse: a 1 to 10 energy check-in written into your timeline, your chosen trackers over the week, your gratitude notes, and a streak.',
      uses: USES,
      version: '2.0',
      addToCaptureMenu: true,
      addToMoreMenu: true,
      addToWidgets: true,
    });
    startSnapshots(plugin);
    onPrefsChange(plugin, () => applyNomieValues());
  // Nomie's widget settings read the widgets this plugin offers from 'widgets' (id, name and emoji).
  // This plugin offers one widget, so the list has one entry.
  plugin.onRegistered(async () => {
    await plugin.storage.init();
    await plugin.storage.setItem('widgets', [{ widgetid: 'main', name: 'Pulse', emoji: '💗' }]);
  });
  plugin.onRegistered(async () => {
      applyNomieValues();
      await load();
      await refresh();
    });
    plugin.onLaunch(() => launchCheck());
    plugin.onNote(async (payload: any) => {
      const text: string = payload?.note || '';
      if (text.includes('#pulse') || text.includes('#gratitude')) await refresh();
    });
    plugin.onWidget(async () => {
      view = 'widget';
      applyNomieValues();
      if (!ready) await load();
      await refresh();
    });
    plugin.onUIOpened(async () => {
      view = 'modal';
      applyNomieValues();
      offerTracker(plugin, { tag: 'pulse', label: t('trackerLabel'), emoji: '💓', color: '#D6336C' });
      if (!ready) await load();
      await refresh();
    });
  });
</script>

<div class="card" class:widget={view === 'widget'} style="--page: {palette.page}; --card: {palette.card}; --text: {palette.text}; --muted: {palette.textSecondary}; --line: {palette.separator}; --fill: {palette.fill}; --tint: {palette.tint}; --on-tint: {palette.onTint}; --tint-soft: {palette.tintSoft}; --fill: {palette.fill}; --tint-text: {tintText}; --glass-fill: {glass.fill}; --glass-edge: {glass.edge}; --glass-blur: {glass.blur}; --glass-shadow: {glass.shadow}; --scale: {scale};">
  {#if view !== 'widget'}
    <header class="top"><h1>{t('title')}</h1></header>
  {/if}
  {#if view === 'widget'}
    <div class="head">
      <span aria-hidden="true">💗</span>
      <span>{t('widgetEnergy', { v: average ?? '–' })}</span>
      <span class="meta">🔥 {streak}</span>
    </div>
    <button class="primary wide" onclick={checkIn} disabled={busy || !!todayCheckin}>{todayCheckin ? t('checkedIn', { e: todayCheckin.energy }) : t('checkIn')}</button>
  {:else}
    <p class="muted">{today.toLocaleDateString(currentLanguage(), { weekday: 'long', day: 'numeric', month: 'long' })}</p>

    <section class="panel">
      {#if todayCheckin}
        <div class="big">{todayCheckin.energy}<span class="of"> / 10</span></div>
        <p class="muted">{t('youCheckedIn')}</p>
      {:else}
        <p>{t('howEnergy')}</p>
        <button class="primary" onclick={checkIn} disabled={busy}>{t('checkIn')}</button>
      {/if}
      {#if message}<p class="muted">{message}</p>{/if}
    </section>

    <h2>{t('lastSevenDays')}</h2>
    <section class="panel">
      <p>{t('avgLine', { avg: average ?? '–', n: streak, unit: streak === 1 ? t('dayOne') : t('dayMany') })}</p>
      <div class="week">
        {#each series as d (d.date.toDateString())}
          <div class="col">
            <div class="column"><div style="height: {(d.energy / 10) * 100}%"></div></div>
            <span class="label">{d.date.toLocaleDateString(currentLanguage(), { weekday: 'short' })}</span>
          </div>
        {/each}
      </div>
    </section>

    <h2>{t('gratitude')}</h2>
    <section class="panel">
      <p>{t('notesLine', { n: gratitudeCount, unit: gratitudeCount === 1 ? t('noteOne') : t('noteMany') })}</p>
      <button class="link" onclick={reflect}>{t('writeReflection')}</button>
    </section>

    <h2>{t('trackers')}</h2>
    <section class="panel list">
      {#each trackers as tr (tr.tag)}
        <button class="row" onclick={() => openTracker(tr.tag)}>
          <span>{tr.emoji} {tr.name}</span>
          <span class="muted">{t('thisWeek', { n: tr.values.reduce((a, b) => a + b, 0) })}</span>
        </button>
      {:else}
        <p class="muted">{t('noTrackers')}</p>
      {/each}
      <button class="link" onclick={pickTrackers}>{t('chooseTrackers')}</button>
    </section>

    <h2>{t('settings')}</h2>
    <section class="panel">
      <label class="switch-row"><span>{t('addLocation')}</span><input class="toggle" type="checkbox" role="switch" checked={shareLocation} onchange={toggleLocation} /></label>
      <button class="ghost" onclick={resetAll}>{t('resetPulse')}</button>
    </section>
  {/if}
</div>

<style>
  /* the app's text: its iOS font stack, with the app's smoothing */
  :global(body) { margin: 0; font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Text', system-ui, sans-serif; -webkit-font-smoothing: antialiased; --ios-font-rounded: ui-rounded, -apple-system, system-ui, sans-serif; }
  /* the header is a Liquid Glass bar (D-glass): it stays at the top and the content scrolls under it */
  .top { position: sticky; top: 0; z-index: 2; margin: -16px -16px 8px; padding: 16px 16px 10px; background: var(--glass-fill); -webkit-backdrop-filter: var(--glass-blur); backdrop-filter: var(--glass-blur); border-bottom: 1px solid var(--glass-edge); }
  .card { box-sizing: border-box; min-height: 100vh; padding: 16px; background: var(--page); color: var(--text); font-size: calc(16px * var(--scale)); line-height: 1.4; }
  .card.widget { min-height: 0; padding: 12px; font-size: calc(14px * var(--scale)); }
  h1 { margin: 0; font-size: calc(26px * var(--scale)); font-weight: 700; }
  h2 { margin: 20px 0 6px; font-size: calc(13px * var(--scale)); font-weight: 600; color: var(--muted); text-transform: uppercase; letter-spacing: 0.04em; }
  .muted { margin: 4px 0; color: var(--muted); }
  .panel { padding: 16px; border-radius: 16px; background: var(--card); }
  .list { padding: 4px 16px; }
  .head { display: flex; align-items: center; gap: 8px; font-weight: 600; }
  .meta { margin-left: auto; }
  .big { font-family: var(--ios-font-rounded); font-size: calc(44px * var(--scale)); font-weight: 700; line-height: 1; color: var(--tint); }
  .of { font-size: calc(20px * var(--scale)); font-weight: 400; color: var(--muted); }
  .primary, .ghost { padding: 12px 16px; border-radius: 12px; font: inherit; font-weight: 600; cursor: pointer; border: 0; }
  .primary { background: var(--tint); color: var(--on-tint); }
  .primary:disabled { opacity: 0.45; cursor: default; }
  .ghost { background: var(--fill); color: var(--text); margin-top: 8px; }
  .wide { width: 100%; margin-top: 6px; }
  .link { border: 0; background: transparent; color: var(--tint-text); font: inherit; padding: 8px 0; cursor: pointer; }
  .row { display: flex; justify-content: space-between; width: 100%; padding: 10px 0; border: 0; border-top: 1px solid var(--line); background: transparent; color: inherit; font: inherit; text-align: left; cursor: pointer; }
  .row:first-of-type { border-top: 0; }
  .week { display: flex; gap: 6px; height: 120px; align-items: flex-end; margin-top: 10px; }
  .col { flex: 1; display: flex; flex-direction: column; align-items: center; height: 100%; }
  .column { flex: 1; width: 100%; display: flex; align-items: flex-end; }
  .column > div { width: 100%; min-height: 2px; background: var(--tint); border-radius: 4px 4px 0 0; }
  .label { font-size: calc(12px * var(--scale)); color: var(--muted); }
  .switch-row { display: flex; justify-content: space-between; align-items: center; gap: 12px; }
  /* an iOS switch: the track is green when on, grey when off, and the knob slides across (the input keeps its checkbox semantics) */
  .toggle { appearance: none; -webkit-appearance: none; position: relative; flex-shrink: 0; width: 51px; height: 31px; margin: 0; padding: 0; border: 0; border-radius: 16px; background: #8e8e93; cursor: pointer; transition: background 0.2s; }
  .toggle::after { content: ""; position: absolute; top: 2px; left: 2px; width: 27px; height: 27px; border-radius: 50%; background: #fff; box-shadow: 0 2px 4px rgba(0, 0, 0, 0.25); transition: transform 0.2s; }
  .toggle:checked { background: #34c759; }
  .toggle:checked::after { transform: translateX(20px); }
  .toggle:focus-visible { outline: 2px solid currentColor; outline-offset: 2px; }
  .toggle:disabled { opacity: 0.4; cursor: default; }
</style>
