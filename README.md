/**
 * Unlimited Trail — Cloudflare Worker (bepul reja)
 *
 * Binding:   DB  (D1 database)
 * Variables: BOT_TOKEN (secret), WEBHOOK_SECRET (secret), ADMIN_CHAT_ID,
 *            DEST_URL  (https://<user>.github.io/<repo>/destinations.json),
 *            APP_URL   (https://<user>.github.io/<repo>/miniapp.html),
 *            ALLOW_ORIGIN (ixtiyoriy, masalan https://<user>.github.io)
 */

const MAX_ACCURACY = 50;     // m
const MAX_PHOTO = 3 * 1024 * 1024;
const MAX_ATTEMPTS_PER_DAY = 15;
const enc = new TextEncoder();

export default {
  async fetch(req, env) {
    const url = new URL(req.url);
    const cors = {
      "Access-Control-Allow-Origin": env.ALLOW_ORIGIN || "*",
      "Access-Control-Allow-Headers": "Authorization, Content-Type",
      "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
    };
    if (req.method === "OPTIONS") return new Response(null, { headers: cors });

    try {
      if (url.pathname === "/webhook" && req.method === "POST") {
        if (req.headers.get("X-Telegram-Bot-Api-Secret-Token") !== env.WEBHOOK_SECRET)
          return new Response("forbidden", { status: 403 });
        await handleUpdate(await req.json(), env);
        return new Response("ok");
      }

      if (url.pathname.startsWith("/api/")) {
        const user = await auth(req, env);
        if (!user) return json({ error: "Telegram orqali kiring" }, 401, cors);
        await env.DB.prepare(
          "INSERT INTO users(id,name,username,created) VALUES(?,?,?,?) " +
          "ON CONFLICT(id) DO UPDATE SET name=excluded.name, username=excluded.username"
        ).bind(user.id, fullName(user), user.username || null, Date.now()).run();

        if (url.pathname === "/api/state" && req.method === "GET") return json(await getState(env, user.id), 200, cors);
        if (url.pathname === "/api/visit" && req.method === "POST") return await postVisit(req, env, user, cors);
        if (url.pathname === "/api/finisher/request" && req.method === "POST") return await finisherRequest(env, user, cors);
        if (url.pathname === "/api/finisher/medal" && req.method === "POST") return await finisherMedal(env, user, cors);
      }
      return json({ error: "Topilmadi" }, 404, cors);
    } catch (e) {
      return json({ error: "Server xatosi" }, 500, cors);
    }
  },
};

/* ---------- yordamchilar ---------- */
function json(obj, status = 200, extra = {}) {
  return new Response(JSON.stringify(obj), { status, headers: { "Content-Type": "application/json", ...extra } });
}
function fullName(u) { return [u.first_name, u.last_name].filter(Boolean).join(" ") || "Explorer"; }
function hex(buf) { return [...new Uint8Array(buf)].map((b) => b.toString(16).padStart(2, "0")).join(""); }
async function hmac(key, data) {
  const k = await crypto.subtle.importKey("raw", typeof key === "string" ? enc.encode(key) : key,
    { name: "HMAC", hash: "SHA-256" }, false, ["sign"]);
  return crypto.subtle.sign("HMAC", k, enc.encode(data));
}
function rid(n) {
  const c = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789"; let s = "";
  const r = crypto.getRandomValues(new Uint8Array(n));
  for (let i = 0; i < n; i++) s += c[r[i] % c.length];
  return s;
}

/* Telegram initData tekshiruvi (rasmiy algoritm) */
async function auth(req, env) {
  const h = req.headers.get("Authorization") || "";
  if (!h.startsWith("tma ")) return null;
  const p = new URLSearchParams(h.slice(4));
  const hash = p.get("hash");
  if (!hash) return null;
  p.delete("hash");
  const str = [...p.entries()].sort((a, b) => (a[0] < b[0] ? -1 : 1)).map(([k, v]) => k + "=" + v).join("\n");
  const secret = await hmac("WebAppData", env.BOT_TOKEN);
  const calc = hex(await hmac(secret, str));
  if (calc !== hash) return null;
  if (Date.now() / 1000 - Number(p.get("auth_date") || 0) > 86400) return null;
  try { return JSON.parse(p.get("user")); } catch { return null; }
}

async function getDests(env) {
  const r = await fetch(env.DEST_URL, { cf: { cacheTtl: 300, cacheEverything: true } });
  return r.json();
}

function dist(a, b, c, d) {
  const R = 6371000, r = Math.PI / 180, dl = (c - a) * r, dg = (d - b) * r;
  const x = Math.sin(dl / 2) ** 2 + Math.cos(a * r) * Math.cos(c * r) * Math.sin(dg / 2) ** 2;
  return 2 * R * Math.atan2(Math.sqrt(x), Math.sqrt(1 - x));
}

/* Avtomatik qaror: serverda hisoblanadi, mijozga ishonilmaydi */
function decide(d, g) {
  if (!g) return { s: "review", why: "GPS olinmadi", dist: null };
  if (d.lat == null) return { s: "review", why: "Manzil koordinatasi kiritilmagan", dist: null };
  const dd = Math.round(dist(g.lat, g.lng, d.lat, d.lng));
  if (g.acc == null) return { s: "review", why: "GPS aniqligi noma’lum", dist: dd };
  if (g.acc > MAX_ACCURACY) return { s: "review", why: "GPS aniqligi past (" + Math.round(g.acc) + " m)", dist: dd };
  const r = d.radius || 200;
  if (dd <= r) return { s: "verified", why: "Radius ichida (" + dd + " m)", dist: dd };
  if (dd <= r * 3) return { s: "review", why: "Radiusga yaqin (" + dd + " m)", dist: dd };
  return { s: "rejected", why: "Manzildan uzoqda (" + dd + " m)", dist: dd };
}

/* ---------- Telegram API ---------- */
async function tg(env, method, body) {
  const isForm = body instanceof FormData;
  const r = await fetch(`https://api.telegram.org/bot${env.BOT_TOKEN}/${method}`, {
    method: "POST",
    headers: isForm ? undefined : { "Content-Type": "application/json" },
    body: isForm ? body : JSON.stringify(body),
  });
  return r.json();
}
const notify = (env, uid, text) => tg(env, "sendMessage", { chat_id: uid, text }).catch(() => {});

/* ---------- API ---------- */
async function getState(env, uid) {
  const v = await env.DB.prepare(
    "SELECT id,dest,status,why,t,offline,dist,acc FROM visits WHERE user_id=? ORDER BY t"
  ).bind(uid).all();
  const f = await env.DB.prepare("SELECT id,medal FROM finisher WHERE user_id=?").bind(uid).first();
  return { visits: v.results || [], finisher: f ? { id: f.id, medal: !!f.medal } : null };
}

async function postVisit(req, env, user, cors) {
  const form = await req.formData();
  const destId = String(form.get("dest") || "");
  const photo = form.get("photo");
  if (!photo || typeof photo === "string" || !photo.size) return json({ error: "Foto kerak" }, 400, cors);
  if (photo.size > MAX_PHOTO) return json({ error: "Foto juda katta" }, 413, cors);

  const data = await getDests(env);
  const d = data.dests.find((x) => x.id === destId);
  if (!d) return json({ error: "Manzil topilmadi" }, 400, cors);

  const lat = parseFloat(form.get("lat")), lng = parseFloat(form.get("lng")), acc = parseFloat(form.get("acc"));
  const g = Number.isFinite(lat) && Number.isFinite(lng) ? { lat, lng, acc: Number.isFinite(acc) ? acc : null } : null;

  const ex = await env.DB.prepare("SELECT status FROM visits WHERE user_id=? AND dest=?").bind(user.id, destId).all();
  const sts = (ex.results || []).map((x) => x.status);
  if (sts.includes("verified")) return json({ error: "Bu manzil allaqachon tasdiqlangan" }, 409, cors);
  if (sts.includes("review")) return json({ error: "Bu tashrif tekshiruvda" }, 409, cors);
  const today = await env.DB.prepare("SELECT COUNT(*) c FROM visits WHERE user_id=? AND t>?")
    .bind(user.id, Date.now() - 86400000).first();
  if (today.c >= MAX_ATTEMPTS_PER_DAY) return json({ error: "Bugungi urinishlar limiti tugadi" }, 429, cors);

  const res = decide(d, g);
  const id = "V-" + Date.now().toString(36) + rid(3);
  let fileId = null;

  if (res.s !== "rejected") {
    const who = fullName(user) + (user.username ? " (@" + user.username + ")" : "");
    const caption =
      `🧭 ${who}\n📍 ${d.name}\n` +
      (res.s === "verified" ? "✅ Avtomatik tasdiqlandi" : "🔎 Qo‘lda tekshiruv kerak") +
      `\nSabab: ${res.why}\n` +
      (g ? `GPS: ${g.lat.toFixed(5)}, ${g.lng.toFixed(5)} (±${g.acc == null ? "?" : Math.round(g.acc)} m)\n` : "GPS: yo‘q\n") +
      (form.get("offline") === "1" ? "Oflayn rejimda olingan\n" : "") +
      `ID: ${id}`;
    const kb = res.s === "verified"
      ? [[{ text: "❌ Bekor qilish", callback_data: "r:" + id }]]
      : [[{ text: "✅ Tasdiqlash", callback_data: "a:" + id }, { text: "❌ Rad etish", callback_data: "r:" + id }]];
    const fd = new FormData();
    fd.append("chat_id", env.ADMIN_CHAT_ID);
    fd.append("photo", photo, "visit.jpg");
    fd.append("caption", caption.slice(0, 1000));
    fd.append("reply_markup", JSON.stringify({ inline_keyboard: kb }));
    const sent = await tg(env, "sendPhoto", fd);
    if (!sent.ok) return json({ error: "Adminga yuborib bo‘lmadi. Keyinroq urinib ko‘ring." }, 502, cors);
    fileId = sent.result.photo.slice(-1)[0].file_id;
  }

  await env.DB.prepare(
    "INSERT INTO visits(id,user_id,dest,status,why,lat,lng,acc,dist,t,offline,photo) VALUES(?,?,?,?,?,?,?,?,?,?,?,?)"
  ).bind(id, user.id, destId, res.s, res.why, g ? g.lat : null, g ? g.lng : null, g ? g.acc : null,
         res.dist, Date.now(), form.get("offline") === "1" ? 1 : 0, fileId).run();

  return json({ id, status: res.s, why: res.why }, 200, cors);
}

async function finisherRequest(env, user, cors) {
  const data = await getDests(env);
  const c = await env.DB.prepare("SELECT COUNT(DISTINCT dest) c FROM visits WHERE user_id=? AND status='verified'")
    .bind(user.id).first();
  if (c.c < data.dests.length) return json({ error: "Hali " + data.dests.length + "/" + data.dests.length + " emas" }, 400, cors);
  const ex = await env.DB.prepare("SELECT user_id FROM finisher WHERE user_id=?").bind(user.id).first();
  if (ex) return json({ ok: true }, 200, cors);
  await env.DB.prepare("INSERT INTO finisher(user_id,req_t) VALUES(?,?)").bind(user.id, Date.now()).run();
  await tg(env, "sendMessage", {
    chat_id: env.ADMIN_CHAT_ID,
    text: `🏁 Finisher so‘rovi\n${fullName(user)}${user.username ? " (@" + user.username + ")" : ""}\nTelegram ID: ${user.id}\n${data.dests.length}/${data.dests.length} tasdiqlangan. Tashriflarni tekshiring.`,
    reply_markup: { inline_keyboard: [[{ text: "🏁 Finisher ID berish", callback_data: "f:" + user.id }]] },
  });
  return json({ ok: true }, 200, cors);
}

async function finisherMedal(env, user, cors) {
  const f = await env.DB.prepare("SELECT id,medal FROM finisher WHERE user_id=?").bind(user.id).first();
  if (!f || !f.id) return json({ error: "Finisher ID hali berilmagan" }, 400, cors);
  if (!f.medal) {
    await env.DB.prepare("UPDATE finisher SET medal=1, medal_t=? WHERE user_id=?").bind(Date.now(), user.id).run();
    await tg(env, "sendMessage", {
      chat_id: env.ADMIN_CHAT_ID,
      text: `📦 Medal buyurtmasi\n${fullName(user)}${user.username ? " (@" + user.username + ")" : ""}\nFinisher ID: ${f.id}`,
    });
  }
  return json({ ok: true }, 200, cors);
}

/* ---------- Telegram webhook (bot + admin tugmalari) ---------- */
async function handleUpdate(u, env) {
  if (u.message && u.message.text) {
    const m = u.message, t = m.text;
    if (t.startsWith("/id")) {
      await tg(env, "sendMessage", { chat_id: m.chat.id, text: "Chat ID: " + m.chat.id });
    } else if (t.startsWith("/start") && m.chat.type === "private") {
      await tg(env, "sendMessage", {
        chat_id: m.chat.id,
        text: "Unlimited Trail: O‘zbekistonning 18 ta tabiiy maskanini kashf eting, tashrifni GPS + foto bilan tasdiqlang.",
        reply_markup: { inline_keyboard: [[{ text: "Ochish", web_app: { url: env.APP_URL } }]] },
      });
    }
    return;
  }

  const cb = u.callback_query;
  if (!cb || !cb.message) return;
  if (String(cb.message.chat.id) !== String(env.ADMIN_CHAT_ID)) {
    return void tg(env, "answerCallbackQuery", { callback_query_id: cb.id });
  }
  const [act, arg] = (cb.data || "").split(":");
  const admin = fullName(cb.from);
  let done = "";

  if (act === "a" || act === "r") {
    const v = await env.DB.prepare("SELECT * FROM visits WHERE id=?").bind(arg).first();
    if (!v) return void tg(env, "answerCallbackQuery", { callback_query_id: cb.id, text: "Topilmadi" });
    const ns = act === "a" ? "verified" : "rejected";
    if (v.status === ns) return void tg(env, "answerCallbackQuery", { callback_query_id: cb.id, text: "Allaqachon shunday" });
    await env.DB.prepare("UPDATE visits SET status=?, why=? WHERE id=?")
      .bind(ns, (v.why || "") + " · admin: " + (ns === "verified" ? "tasdiqladi" : "rad etdi"), arg).run();
    done = (ns === "verified" ? "✅ Tasdiqlandi" : "❌ Rad etildi") + " — " + admin;
    const base = cb.message.caption || "";
    await tg(env, "editMessageCaption", {
      chat_id: cb.message.chat.id, message_id: cb.message.message_id,
      caption: (base + "\n\n" + done).slice(0, 1024),
      reply_markup: { inline_keyboard: ns === "verified" ? [[{ text: "❌ Bekor qilish", callback_data: "r:" + arg }]] : [] },
    });
    await notify(env, v.user_id, ns === "verified"
      ? "✅ Tashrifingiz tasdiqlandi. Passportingizda yangi stamp ochildi."
      : "❌ Tashrifingiz tasdiqlanmadi. Manzilga borib, qayta yuborishingiz mumkin.");
  } else if (act === "f") {
    await env.DB.prepare("UPDATE finisher SET n=(SELECT COALESCE(MAX(n),0)+1 FROM finisher) WHERE user_id=? AND id IS NULL")
      .bind(arg).run();
    const f = await env.DB.prepare("SELECT n,id FROM finisher WHERE user_id=?").bind(arg).first();
    if (!f) return void tg(env, "answerCallbackQuery", { callback_query_id: cb.id, text: "So‘rov topilmadi" });
    let fid = f.id;
    if (!fid) {
      fid = "UT-2026-" + String(f.n).padStart(5, "0");
      await env.DB.prepare("UPDATE finisher SET id=? WHERE user_id=?").bind(fid, arg).run();
      await notify(env, arg, "🏁 Tabriklaymiz! Finisher ID: " + fid + ". Sertifikat ilovada tayyor.");
    }
    done = "🏁 Finisher ID: " + fid + " — " + admin;
    await tg(env, "editMessageText", {
      chat_id: cb.message.chat.id, message_id: cb.message.message_id,
      text: (cb.message.text || "") + "\n\n" + done,
    });
  }
  await tg(env, "answerCallbackQuery", { callback_query_id: cb.id, text: done.slice(0, 190) });
}

