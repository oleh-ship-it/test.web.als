# test.web.als
<script>
(() => {
  if (window.__ALS_CANVA_PATCH_V1__) return;
  window.__ALS_CANVA_PATCH_V1__ = true;

  const $ = (id) => document.getElementById(id);

  // escape for innerHTML safety + layout stability
  const esc = (s = '') =>
    String(s).replace(/[&<>"']/g, (m) => ({
      '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
    }[m]));
  const escAttr = esc;

  // debounce
  const debounce = (fn, ms = 200) => {
    let t;
    return (...args) => {
      clearTimeout(t);
      t = setTimeout(() => fn(...args), ms);
    };
  };

  // single render scheduler (prevents render storms)
  let queued = false;
  function scheduleRender() {
    if (queued) return;
    queued = true;
    requestAnimationFrame(() => {
      queued = false;
      try { window.renderJobs?.(); } catch (e) { console.error(e); }
      try { window.renderTeam?.(); } catch (e) { console.error(e); }
      try {
        if (window.isAdminIn) window.renderAdmin?.();
      } catch (e) { console.error(e); }
      try {
        if (window.currentUser && $('cabinet-panel')?.classList.contains('open')) window.renderCabinet?.();
      } catch (e) { console.error(e); }
    });
  }

  // favorites fast Set
  let favSet = new Set();
  function syncFavSet() {
    try {
      favSet = new Set((window.currentUser?.user_favorites || '').split(',').filter(Boolean));
    } catch {
      favSet = new Set();
    }
  }

  // cache fallback (if SDK slow)
  const CACHE_KEY = 'als_cache_v1';
  const loadCache = () => {
    try {
      const raw = localStorage.getItem(CACHE_KEY);
      if (!raw) return null;
      const parsed = JSON.parse(raw);
      if (!Array.isArray(parsed?.data)) return null;
      return parsed.data;
    } catch { return null; }
  };
  const saveCache = (data) => {
    try { localStorage.setItem(CACHE_KEY, JSON.stringify({ v: 1, ts: Date.now(), data })); } catch {}
  };

  // ---- patch: filterJobs => debounced scheduleRender
  window.filterJobs = debounce(() => scheduleRender(), 200);

  // ---- patch: isFavorite / toggleFavorite (instant UI)
  window.isFavorite = (jobId) => favSet.has(jobId);

  window.toggleFavorite = async (jobId) => {
    if (!window.currentUser) { window.openAuthModal?.(); return; }

    const next = new Set(favSet);
    if (next.has(jobId)) next.delete(jobId); else next.add(jobId);

    const updated = { ...window.currentUser, user_favorites: Array.from(next).join(',') };

    // optimistic UI
    window.currentUser = updated;
    favSet = next;
    scheduleRender();

    try {
      const res = await window.dataSdk?.update?.(updated);
      if (res?.isOk) {
        window.toast?.(next.has(jobId) ? (window.t?.('added_fav') || 'Added') : (window.t?.('removed_fav') || 'Removed'));
      } else {
        throw new Error(res?.error?.message || 'update failed');
      }
    } catch (e) {
      window.toast?.('Chyba', 'error');
      // залишаю optimistic (бо Canva/SDK інколи віддає isOk із затримкою),
      // але наступний onDataChanged все вирівняє
    }
  };

  // ---- patch: renderJobs with escaping (more stable)
  window.renderJobs = () => {
    const grid = $('jobs-grid');
    const noJobs = $('no-jobs');
    const countEl = $('jobs-count');
    if (!grid || !noJobs || !countEl) return;

    const tFn = window.t || ((k) => k);
    const FLAGS = window.FLAGS || {};

    const search = (($('search-input')?.value) || '').toLowerCase();
    const country = $('country-filter')?.value || 'all';
    const category = $('category-filter')?.value || 'all';

    const jobs = Array.isArray(window.jobsData) ? window.jobsData : [];
    const filtered = jobs.filter(j => {
      const title = (j.job_title || '').toLowerCase();
      const comp = (j.job_company || '').toLowerCase();
      const city = (j.job_city || '').toLowerCase();

      const matchSearch = !search || title.includes(search) || comp.includes(search) || city.includes(search);
      const matchCountry = country === 'all' || j.job_country === country;
      const matchCategory = category === 'all' || j.job_category === category;
      return matchSearch && matchCountry && matchCategory;
    });

    countEl.textContent = filtered.length;

    if (filtered.length === 0) {
      grid.innerHTML = '';
      noJobs.classList.remove('hidden');
      return;
    }
    noJobs.classList.add('hidden');

    grid.innerHTML = filtered.map(j => {
      const benefits = (j.job_benefits || '').split(',').map(b => b.trim()).filter(Boolean);
      const hot = j.job_hot === true || j.job_hot === 'true';
      const fav = favSet.has(j.__backendId);

      return `
        <div class="job-card ${hot ? 'hot' : ''}">
          <div class="flex justify-between items-start mb-4">
            <div>
              <div class="flex items-center gap-2 mb-1">
                ${hot ? '<span class="px-2 py-0.5 text-xs font-bold rounded-full bg-red-500 text-white">🔥 HOT</span>' : ''}
                <span class="text-xl">${esc(FLAGS[j.job_country] || '')}</span>
              </div>
              <h3 class="text-lg font-bold text-slate-800">${esc(j.job_title || '')}</h3>
              <p class="text-sm text-slate-500">${esc(j.job_company || '')} • ${esc(j.job_city || '')}</p>
            </div>
            <div class="flex flex-col items-end gap-2">
              <div class="px-3 py-1 rounded-lg bg-green-500 text-white text-sm font-bold">${esc(j.job_salary || tFn('salary_default') || 'Dohodou')}</div>
              <button onclick="toggleFavorite('${escAttr(j.__backendId)}')" class="fav-btn">${fav ? '❤️' : '🤍'}</button>
            </div>
          </div>
          <div class="flex flex-wrap gap-2 mb-4">
            ${benefits.slice(0, 3).map(b => `<span class="px-2 py-1 rounded-full text-xs bg-orange-100 text-orange-600">${esc(b)}</span>`).join('')}
          </div>
          <button onclick="openJobModal('${escAttr(j.__backendId)}')" class="btn-primary w-full text-sm">📋 ${esc(tFn('more_info') || 'Viac informácií')}</button>
        </div>
      `;
    }).join('');
  };

  // ---- patch: renderTeam with escaping
  window.renderTeam = () => {
    const grid = $('team-grid');
    const noTeam = $('no-team-public');
    if (!grid || !noTeam) return;

    const team = Array.isArray(window.teamData) ? window.teamData : [];
    if (team.length === 0) {
      grid.innerHTML = '';
      noTeam.classList.remove('hidden');
      return;
    }
    noTeam.classList.add('hidden');

    grid.innerHTML = team.map(m => {
      const init = m.team_name ? m.team_name.split(' ').map(w => w[0]).join('').toUpperCase().substring(0, 2) : '?';
      const name = esc(m.team_name || '');
      const role = esc(m.team_role || '');
      const email = esc(m.team_email || '');
      const photo = m.team_photo ? escAttr(m.team_photo) : '';

      return `
        <div class="card p-8 text-center">
          ${
            photo
              ? `<img src="${photo}" alt="${name}" class="w-24 h-24 rounded-full mx-auto mb-4 object-cover"
                   onerror="this.outerHTML='<div class=\\'w-24 h-24 rounded-full mx-auto mb-4 flex items-center justify-center text-2xl font-bold bg-orange-500 text-white\\'>${esc(init)}</div>'">`
              : `<div class="w-24 h-24 rounded-full mx-auto mb-4 flex items-center justify-center text-2xl font-bold bg-orange-500 text-white">${esc(init)}</div>`
          }
          <h3 class="text-lg font-bold text-slate-800">${name}</h3>
          <p class="text-slate-500">${role}</p>
          ${email ? `<p class="text-xs mt-2 text-orange-600">${email}</p>` : ''}
        </div>
      `;
    }).join('');
  };

  // ---- patch: renderCabinet uses favSet + escaping
  window.renderCabinet = () => {
    if (!window.currentUser) return;

    $('cabinet-user-name') && ($('cabinet-user-name').textContent = window.currentUser.name || '');

    const prof = $('cabinet-profile');
    if (prof) {
      prof.innerHTML = `
        <p><strong>📧 Email:</strong> ${esc(window.currentUser.email || '-')}</p>
        <p><strong>📞 Telefón:</strong> ${esc(window.currentUser.phone || '-')}</p>
        <p><strong>💼 Skúsenosti:</strong> ${esc(window.currentUser.experience || '-')}</p>
      `;
    }

    const subs = Array.isArray(window.subsData) ? window.subsData : [];
    const jobs = Array.isArray(window.jobsData) ? window.jobsData : [];
    const FLAGS = window.FLAGS || {};

    const myApps = subs.filter(s => (s.email || '') === (window.currentUser.email || ''));
    $('my-apps-count') && ($('my-apps-count').textContent = `(${myApps.length})`);

    const appsList = $('my-applications');
    const noApps = $('no-my-apps');
    if (appsList && noApps) {
      if (myApps.length === 0) {
        appsList.innerHTML = '';
        noApps.classList.remove('hidden');
      } else {
        noApps.classList.add('hidden');
        appsList.innerHTML = myApps.map(app => {
          const sc = { pending:'status-pending', reviewed:'status-reviewed', accepted:'status-accepted', rejected:'status-rejected' }[app.status || 'pending'];
          const icon = { pending:'⏳', reviewed:'👁️', accepted:'✅', rejected:'❌' }[app.status || 'pending'];
          const dt = app.submitted_at ? new Date(app.submitted_at) : null;
          const ds = dt && !isNaN(dt) ? dt.toLocaleDateString() : '';
          return `
            <div class="p-3 rounded-lg bg-slate-100">
              <div class="flex justify-between items-center">
                <span class="font-medium text-sm text-slate-800">${esc(app.position || '-')}</span>
                <span class="status-badge ${esc(sc)}">${esc(icon)}</span>
              </div>
              <p class="text-xs text-slate-500 mt-1">${esc(ds)}</p>
            </div>
          `;
        }).join('');
      }
    }

    const myFavs = jobs.filter(j => favSet.has(j.__backendId));
    $('my-favs-count') && ($('my-favs-count').textContent = `(${myFavs.length})`);

    const favsList = $('my-favorites');
    const noFavs = $('no-my-favs');
    if (favsList && noFavs) {
      if (myFavs.length === 0) {
        favsList.innerHTML = '';
        noFavs.classList.remove('hidden');
      } else {
        noFavs.classList.add('hidden');
        favsList.innerHTML = myFavs.map(job => `
          <div class="p-3 rounded-lg bg-orange-50 flex justify-between items-center">
            <div>
              <p class="font-medium text-sm text-slate-800">${esc(job.job_title || '')}</p>
              <p class="text-xs text-slate-500">${esc(job.job_company || '')} • ${esc(FLAGS[job.job_country] || '')}</p>
            </div>
            <button onclick="toggleFavorite('${escAttr(job.__backendId)}')" class="fav-btn">❤️</button>
          </div>
        `).join('');
      }
    }
  };

  // ---- patch: dataHandler.onDataChanged (mutate existing handler if доступний)
  // важливо: "const dataHandler" з твого коду не треба перевизначати — ми міняємо метод.
  function patchDataHandler() {
    try {
      if (typeof dataHandler === 'undefined' || !dataHandler) return false;

      const original = dataHandler.onDataChanged?.bind(dataHandler);
      dataHandler.onDataChanged = (data) => {
        try {
          // якщо хочеш — можна викликати original, але він робить багато зайвих renderів
          // тож ми робимо своє (копія твоєї логіки, але без штормів):
          window.allData = data || [];
          window.recordCount = window.allData.length;

          window.jobsData = window.allData.filter(d => d.record_type === 'job');
          window.teamData = window.allData.filter(d => d.record_type === 'team')
            .sort((a, b) => (a.team_order || 0) - (b.team_order || 0));
          window.subsData = window.allData.filter(d => d.record_type === 'submission');
          window.usersData = window.allData.filter(d => d.record_type === 'user');

          saveCache(window.allData);

          if (window.currentUser) {
            const upd = window.usersData.find(u => u.__backendId === window.currentUser.__backendId);
            if (upd) window.currentUser = upd;
          }
          syncFavSet();

          // оновити UI логіну, якщо є
          try { window.updateUserUI?.(); } catch {}

          // якщо Canva відкрила кабінет — перерендер
          scheduleRender();

          // підтримка "total-records" в адмінці
          if ($('total-records')) $('total-records').textContent = window.recordCount;
        } catch (e) {
          console.error('patched onDataChanged error', e);
          // fallback: якщо щось пішло не так — викличемо оригінал
          try { original?.(data); } catch {}
        }
      };

      return true;
    } catch {
      return false;
    }
  }

  // ---- retry init for dataSdk (if it wasn't ready at your original initApp)
  function retryInitDataSdk(retries = 16) {
    if (window.allData?.length) return; // вже є дані — не чіпаємо
    if (window.dataSdk?.init) {
      try { window.dataSdk.init(dataHandler); } catch (e) { console.error(e); }
      return;
    }
    if (retries <= 0) return;
    setTimeout(() => retryInitDataSdk(retries - 1), 250);
  }

  // ---- start patch flow
  // 1) patch handler (with retry, because scripts order in Canva can be weird)
  let tries = 0;
  const tryPatch = () => {
    tries++;
    const ok = patchDataHandler();
    if (!ok && tries < 20) return setTimeout(tryPatch, 200);

    // 2) cache-first render
    if (!window.allData?.length) {
      const cached = loadCache();
      if (cached?.length) {
        try { dataHandler.onDataChanged(cached); } catch {}
      } else {
        scheduleRender();
      }
      retryInitDataSdk();
    } else {
      syncFavSet();
      scheduleRender();
    }

    // 3) attach debounced input listener (optional, but helps)
    const si = $('search-input');
    if (si && !si.__debouncedAttached) {
      si.__debouncedAttached = true;
      si.addEventListener('input', window.filterJobs);
    }
  };

  // run after DOM ready (stable in Canva)
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', tryPatch);
  } else {
    tryPatch();
  }
})();
</script>
