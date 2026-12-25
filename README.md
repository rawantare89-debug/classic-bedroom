<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>غرفة النوم الكلاسيك 3D + VR</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { width: 100%; height: 100%; overflow: hidden; background: #cfc2a6; }
  canvas { display: block; }
  #ui {
    position: fixed; top: 14px; left: 50%; transform: translateX(-50%);
    display: flex; flex-wrap: wrap; justify-content: center; gap: 8px;
    padding: 10px 14px; z-index: 10; width: max-content; max-width: 96vw;
    background: rgba(40, 28, 22, .78); backdrop-filter: blur(6px);
    border: 1px solid rgba(214,178,94,.45);
    border-radius: 14px; font-family: Tahoma, Arial, sans-serif;
  }
  #ui button {
    border: none; cursor: pointer; padding: 8px 14px; border-radius: 9px;
    background: rgba(255,255,255,.12); color: #fff; font-size: 14px;
    font-family: inherit; transition: .2s;
  }
  #ui button:hover { background: #d6b25e; color: #2a1c10; }
  #ui .sep { width: 1px; background: rgba(214,178,94,.5); margin: 0 4px; }
  #hint {
    position: fixed; bottom: 70px; left: 50%; transform: translateX(-50%);
    background: rgba(40,28,22,.75); color: #fff; padding: 7px 18px;
    border-radius: 20px; font: 13px Tahoma, Arial, sans-serif;
    pointer-events: none; z-index: 10; text-align: center; max-width: 94vw;
  }
  #panel {
    position: fixed; left: 14px; top: 118px; width: 240px; z-index: 10;
    max-height: calc(100vh - 175px); overflow-y: auto;
    background: rgba(40,28,22,.84); backdrop-filter: blur(8px);
    border: 1px solid rgba(214,178,94,.45);
    color: #fff; padding: 14px; border-radius: 14px;
    font: 13px Tahoma, Arial, sans-serif; direction: rtl;
  }
  #panel.hide { display: none; }
  #panel h3 { font-size: 15px; margin-bottom: 4px; }
  #panel .rt { margin: 12px 0 6px; color: #e6c27a; font-weight: bold; }
  #panel .tabs { display: flex; gap: 5px; margin-bottom: 8px; }
  #panel .tabs button {
    flex: 1; padding: 6px 2px; border: 1px solid rgba(255,255,255,.25);
    background: transparent; color: #fff; border-radius: 7px; cursor: pointer;
    font: inherit; font-size: 12px; transition: .2s;
  }
  #panel .tabs button.on { background: #d6b25e; color: #2a1c10; border-color: #d6b25e; }
  #panel .swatches { display: flex; flex-wrap: wrap; gap: 7px; }
  #panel .sw {
    width: 28px; height: 28px; border-radius: 50%; cursor: pointer;
    border: 2px solid rgba(255,255,255,.45); transition: .15s; padding: 0;
  }
  #panel .sw:hover { transform: scale(1.15); }
  #panel .sw.on { border-color: #fff; box-shadow: 0 0 0 2px #d6b25e; }
  #panel label { display: flex; align-items: center; justify-content: space-between; margin-top: 10px; }
  #panel input[type=color] { width: 44px; height: 28px; border: none; background: none; cursor: pointer; }
  #panel #btnReset {
    width: 100%; margin-top: 14px; padding: 8px; border: none; border-radius: 8px;
    background: rgba(255,255,255,.16); color: #fff; font: inherit; cursor: pointer;
  }
  #panel #btnReset:hover { background: #c0392b; }
</style>
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
  }
}
</script>
</head>
<body>
<div id="ui">
  <button id="btnPanel">🎨 تخصيص</button>
  <button id="btnTheme">🌙 ليل</button>
  <button id="btnLight">💡 الأنوار: تشغيل</button>
  <button id="btnFire">🔥 المدفأة: تشغيل</button>
  <button id="btnCardboard">📱 VR موبايل</button>
  <span class="sep"></span>
  <button data-view="general">🏠 عام</button>
  <button data-view="bed">🛏️ السرير</button>
  <button data-view="wardrobe">🚪 الأرمواه</button>
  <button data-view="dresser">🪞 التسريحة</button>
  <button data-view="corner">🪑 الركن</button>
  <button data-view="desk">✒️ المكتب</button>
  <button data-view="fireplace">🔥 المدفأة</button>
  <button data-view="cat">🐱 القطة</button>
</div>
<div id="panel">
  <h3>🎨 تخصيص الغرفة</h3>
  <div class="rt">الحيطان</div>
  <div class="tabs">
    <button data-wt="all" class="on">الكل</button>
    <button data-wt="back">الخلفية</button>
    <button data-wt="sides">الجانبية</button>
  </div>
  <div class="swatches" id="wallSw"></div>
  <label>لون مخصص <input type="color" id="wallCustom" value="#e3d6b4"></label>
  <div class="rt">الأرضية</div>
  <div class="tabs">
    <button data-fl="mahogany" class="on">ماهوجني</button>
    <button data-fl="oak">بلوط</button>
    <button data-fl="walnut">جوز</button>
    <button data-fl="marble">رخام</button>
  </div>
  <div class="rt">لون الخشب (الأثاث)</div>
  <div class="swatches" id="woodSw"></div>
  <div class="rt">غطاء السرير والراس</div>
  <div class="swatches" id="bedSw"></div>
  <div class="rt">الستائر والكانوبي</div>
  <div class="swatches" id="curSw"></div>
  <button id="btnReset">↺ إعادة الضبط</button>
</div>
<div id="hint">اسحب بالماوس للدوران • العجلة للتقريب • زر الماوس اليمين للتحريك</div>
<script type="module">
import * as THREE from "three";
import { OrbitControls } from "three/addons/controls/OrbitControls.js";
import { RoundedBoxGeometry } from "three/addons/geometries/RoundedBoxGeometry.js";
import { VRButton } from "three/addons/webxr/VRButton.js";
import { XRControllerModelFactory } from "three/addons/webxr/XRControllerModelFactory.js";
import { StereoEffect } from "three/addons/effects/StereoEffect.js";
/* =====================================================
   المشهد والكاميرا
===================================================== */
const scene = new THREE.Scene();
scene.background = new THREE.Color(0xcfdde8);
const camera = new THREE.PerspectiveCamera(60, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 1.9, 4.7);
// Rig للكاميرا (علشان نحرك اللاعب في VR)
const rig = new THREE.Group();
rig.add(camera);
scene.add(rig);
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.xr.enabled = true;
document.body.appendChild(renderer.domElement);
document.body.appendChild(VRButton.createButton(renderer));
const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1.4, -2.5);
controls.enableDamping = true;
controls.dampingFactor = 0.07;
controls.minDistance = 0.5;
controls.maxDistance = 8;
controls.maxPolarAngle = 1.6;
controls.update();
/* =====================================================
   الإضاءة
===================================================== */
const hemi = new THREE.HemisphereLight(0xffffff, 0xd8c8b0, 1.8);
scene.add(hemi);
const sun = new THREE.DirectionalLight(0xfff0d0, 2.6);
sun.position.set(9, 3.4, -1);
sun.target.position.set(-3, 0, -3);
sun.castShadow = true;
sun.shadow.mapSize.set(2048, 2048);
sun.shadow.camera.left = -9;
sun.shadow.camera.right = 9;
sun.shadow.camera.top = 9;
sun.shadow.camera.bottom = -9;
sun.shadow.camera.near = 0.5;
sun.shadow.camera.far = 30;
sun.shadow.bias = -0.0004;
sun.shadow.normalBias = 0.03;
scene.add(sun, sun.target);
const lampLights = [];
const glows = [];
/* =====================================================
   دوال مساعدة
===================================================== */
const $ = id => document.getElementById(id);
const mat = (c, o) => (c && c.isMaterial)
  ? c
  : new THREE.MeshStandardMaterial({ color: c, roughness: 0.85, ...o });
function addM(geo, m, x, y, z, parent) {
  const mesh = new THREE.Mesh(geo, m);
  mesh.position.set(x, y, z);
  mesh.castShadow = true;
  mesh.receiveShadow = true;
  parent.add(mesh);
  return mesh;
}
const box  = (w,h,d,c,x,y,z,p=scene,o) => addM(new THREE.BoxGeometry(w,h,d), mat(c,o), x,y,z,p);
const rbox = (w,h,d,r,c,x,y,z,p=scene,o) => addM(new RoundedBoxGeometry(w,h,d,3,r), mat(c,o), x,y,z,p);
const cyl  = (rt,rb,h,c,x,y,z,p=scene,seg=24,o) => addM(new THREE.CylinderGeometry(rt,rb,h,seg), mat(c,o), x,y,z,p);
const cone = (r,h,c,x,y,z,p=scene,seg=14,o) => addM(new THREE.ConeGeometry(r,h,seg), mat(c,o), x,y,z,p);
const sph  = (r,c,x,y,z,p=scene,sx=1,sy=1,sz=1,o) => {
  const m = addM(new THREE.SphereGeometry(r,24,16), mat(c,o), x,y,z,p);
  m.scale.set(sx,sy,sz);
  return m;
};
// مخرطة (للأعمدة والأرجل والفازات)
const lathe = (pts,c,x,y,z,p=scene,o) =>
  addM(new THREE.LatheGeometry(pts.map(([r,h]) => new THREE.Vector2(r,h)), 22),
       mat(c, { side: THREE.DoubleSide, ...o }), x,y,z,p);
// أنبوب منحني
function tube(pts, r, c, p = scene, seg = 24) {
  const curve = new THREE.CatmullRomCurve3(pts.map(a => new THREE.Vector3(...a)));
  const m = new THREE.Mesh(new THREE.TubeGeometry(curve, seg, r, 8, false), mat(c));
  m.castShadow = true;
  p.add(m);
  return m;
}
function group(x, y, z, ry = 0, p = scene) {
  const g = new THREE.Group();
  g.position.set(x, y, z);
  g.rotation.y = ry;
  p.add(g);
  return g;
}
// شكل مقوّس (للراس والتيجان)
function archShape(a, sh, top) {
  const s = new THREE.Shape();
  s.moveTo(-a, 0); s.lineTo(a, 0); s.lineTo(a, sh);
  s.bezierCurveTo(a, sh + (top - sh) * 0.55, a * 0.45, top, 0, top);
  s.bezierCurveTo(-a * 0.45, top, -a, sh + (top - sh) * 0.55, -a, sh);
  s.lineTo(-a, 0);
  return s;
}
function extr(shape, depth, c, x, y, z, p, bevel = 0.015) {
  const geo = new THREE.ExtrudeGeometry(shape, {
    depth, bevelEnabled: true, bevelSize: bevel, bevelThickness: bevel,
    bevelSegments: 2, curveSegments: 24
  });
  return addM(geo, mat(c), x, y, z, p);
}
function glow(color = 0xffd9a0, k = 1, base = 0xfff4e0) {
  const m = new THREE.MeshStandardMaterial({
    color: base, emissive: color, emissiveIntensity: 0,
    roughness: 0.5, side: THREE.DoubleSide
  });
  glows.push({ m, k });
  return m;
}
function plight(x, y, z, k, parent = scene, color = 0xffd2a0) {
  const l = new THREE.PointLight(color, k, 9, 2);
  l.position.set(x, y, z);
  l.userData.k = k;
  parent.add(l);
  lampLights.push(l);
  return l;
}
// تغيير الألوان بنعومة
const fades = [];
function fadeTo(material, hex, k = 1) {
  let f = fades.find(o => o.m === material);
  if (!f) { f = { m: material, c: new THREE.Color() }; fades.push(f); }
  f.c.set(hex).multiplyScalar(k);
}
const tintHex = (hex, k) => new THREE.Color(hex).multiplyScalar(k).getHex();
/* =====================================================
   الألوان والخامات
===================================================== */
const DEF = { wall: 0xe3d6b4, bed: 0x2f4b7c, cur: 0x7a2230, wood: 0x5b3825 };
const trimMat  = mat(0xf6f1e7);
const trim2    = mat(0xe9e1cf);
const gold = new THREE.MeshStandardMaterial({
  color: 0xd6b25e, metalness: 0.4, roughness: 0.4,
  emissive: 0x3a2a08, emissiveIntensity: 0.5, side: THREE.DoubleSide
});
const goldDark = new THREE.MeshStandardMaterial({
  color: 0x9c7a2e, metalness: 0.4, roughness: 0.45, side: THREE.DoubleSide
});
const mirrorMat = new THREE.MeshStandardMaterial({
  color: 0xcfe3ea, roughness: 0.05, metalness: 0.1,
  emissive: 0x6f8f9a, emissiveIntensity: 0.3
});
const marbleMat = mat(0xf0ece4, { roughness: 0.2 });
const porcelain = mat(0xf4f0e6, { roughness: 0.2 });
const bluePorc  = mat(0x3f5f9a, { roughness: 0.2 });
const cream = 0xf3ead2;
// خامات قابلة للتغيير
const woodMat  = mat(DEF.wood, { roughness: 0.55 });
const woodDark = mat(tintHex(DEF.wood, 0.65), { roughness: 0.55 });
const woodLt   = mat(tintHex(DEF.wood, 1.35), { roughness: 0.55 });
const bedTop   = mat(DEF.bed, { roughness: 0.95 });
const bedSide  = mat(tintHex(DEF.bed, 0.82), { roughness: 0.95 });
const bedHead  = mat(DEF.bed, { roughness: 0.95 });
const curA     = mat(DEF.cur, { roughness: 0.95, side: THREE.DoubleSide });
const curB     = mat(tintHex(DEF.cur, 0.8), { roughness: 0.95, side: THREE.DoubleSide });
const velvetA  = mat(0x7b2a35, { roughness: 0.95 });
const velvetB  = mat(0x93404b, { roughness: 0.95 });
const papers = { back: [], side: [] };
/* =====================================================
   الخامات المرسومة (Canvas)
===================================================== */
function canvas(w, h) {
  const c = document.createElement("canvas");
  c.width = w; c.height = h;
  return [c, c.getContext("2d")];
}
function texFrom(c, rx = 1, ry = 1, repeat = true) {
  const t = new THREE.CanvasTexture(c);
  if (repeat) { t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(rx, ry); }
  t.colorSpace = THREE.SRGBColorSpace;
  t.anisotropy = 8;
  return t;
}
// باركيه
function parquetTex(h, s, l) {
  const [c, g] = canvas(1024, 1024);
  const n = 8, cs = 1024 / n, pl = 4, pw = cs / pl;
  for (let i = 0; i < n; i++) for (let j = 0; j < n; j++) {
    const hz = (i + j) % 2 === 0;
    for (let k = 0; k < pl; k++) {
      const x = hz ? i * cs : i * cs + k * pw;
      const y = hz ? j * cs + k * pw : j * cs;
      const w = hz ? cs : pw, hh = hz ? pw : cs;
      g.fillStyle = `hsl(${h + Math.random() * 6},${s + Math.random() * 8}%,${l + Math.random() * 8}%)`;
      g.fillRect(x, y, w, hh);
      g.strokeStyle = "rgba(40,20,8,.14)"; g.lineWidth = 1;
      for (let q = 0; q < 3; q++) {
        g.beginPath();
        if (hz) { const yy = y + Math.random() * hh; g.moveTo(x, yy); g.lineTo(x + w, yy + (Math.random() - .5) * 3); }
        else { const xx = x + Math.random() * w; g.moveTo(xx, y); g.lineTo(xx + (Math.random() - .5) * 3, y + hh); }
        g.stroke();
      }
      g.strokeStyle = "rgba(25,12,4,.6)"; g.lineWidth = 2;
      g.strokeRect(x, y, w, hh);
    }
  }
  return texFrom(c, 2, 2);
}
// رخام شطرنج
function marbleTex() {
  const [c, g] = canvas(1024, 1024);
  const n = 8, s = 1024 / n;
  for (let i = 0; i < n; i++) for (let j = 0; j < n; j++) {
    const dark = (i + j) % 2;
    g.fillStyle = dark ? "#2b2b30" : "#efece6";
    g.fillRect(i * s, j * s, s, s);
    g.strokeStyle = dark ? "rgba(140,140,150,.35)" : "rgba(150,140,125,.35)";
    g.lineWidth = 1.5;
    for (let k = 0; k < 5; k++) {
      g.beginPath();
      g.moveTo(i * s + Math.random() * s, j * s);
      g.bezierCurveTo(i * s + Math.random() * s, j * s + s * .3,
                      i * s + Math.random() * s, j * s + s * .6,
                      i * s + Math.random() * s, j * s + s);
      g.stroke();
    }
  }
  g.strokeStyle = "rgba(0,0,0,.4)"; g.lineWidth = 2;
  for (let i = 0; i <= n; i++) {
    g.beginPath(); g.moveTo(i * s, 0); g.lineTo(i * s, 1024); g.stroke();
    g.beginPath(); g.moveTo(0, i * s); g.lineTo(1024, i * s); g.stroke();
  }
  return texFrom(c, 2.5, 2.5);
}
// ورق حيطان داماسك
function damaskTex() {
  const [c, g] = canvas(256, 256);
  g.fillStyle = "#ffffff"; g.fillRect(0, 0, 256, 256);
  g.fillStyle = "rgba(0,0,0,.035)";
  for (let x = 0; x < 256; x += 32) g.fillRect(x, 0, 3, 256);
  function orn(x, y) {
    g.save(); g.translate(x, y);
    g.fillStyle = "rgba(0,0,0,.13)";
    g.beginPath(); g.moveTo(0, -58);
    g.bezierCurveTo(30, -30, 30, 10, 0, 38);
    g.bezierCurveTo(-30, 10, -30, -30, 0, -58); g.fill();
    [-1, 1].forEach(s => {
      g.beginPath(); g.moveTo(0, 30);
      g.bezierCurveTo(s * 40, 20, s * 55, -10, s * 35, -35);
      g.bezierCurveTo(s * 45, -5, s * 25, 15, 0, 38); g.fill();
      g.beginPath(); g.arc(s * 38, -38, 6, 0, 7); g.fill();
    });
    g.beginPath(); g.arc(0, 50, 7, 0, 7); g.fill();
    g.beginPath(); g.arc(0, -64, 5, 0, 7); g.fill();
    g.restore();
  }
  orn(64, 64); orn(192, 192);
  g.fillStyle = "rgba(0,0,0,.09)";
  [[192, 64], [64, 192]].forEach(([x, y]) => {
    g.beginPath(); g.arc(x, y, 12, 0, 7); g.fill();
    g.beginPath(); g.arc(x, y, 5, 0, 7); g.fillStyle = "rgba(255,255,255,.5)"; g.fill();
    g.fillStyle = "rgba(0,0,0,.09)";
  });
  return texFrom(c, 1, 1);
}
// سجادة فارسي
function rugTex() {
  const [c, g] = canvas(1000, 720);
  g.fillStyle = "#e9dcc0"; g.fillRect(0, 0, 1000, 720);
  g.strokeStyle = "rgba(90,70,40,.5)"; g.lineWidth = 1;
  for (let y = 0; y < 720; y += 6) {
    g.beginPath(); g.moveTo(0, y); g.lineTo(18, y); g.moveTo(982, y); g.lineTo(1000, y); g.stroke();
  }
  g.fillStyle = "#1f2f55"; g.fillRect(24, 24, 952, 672);
  g.fillStyle = "#6e1a26"; g.fillRect(100, 100, 800, 520);
  const dia = (x, y, r, col) => {
    g.fillStyle = col; g.beginPath();
    g.moveTo(x, y - r); g.lineTo(x + r * .7, y); g.lineTo(x, y + r); g.lineTo(x - r * .7, y);
    g.closePath(); g.fill();
  };
  for (let x = 60; x < 960; x += 44) { dia(x, 62, 15, "#d6b25e"); dia(x, 658, 15, "#d6b25e"); }
  for (let y = 100; y < 640; y += 44) { dia(62, y, 15, "#d6b25e"); dia(938, y, 15, "#d6b25e"); }
  g.strokeStyle = "#d6b25e"; g.lineWidth = 4; g.strokeRect(100, 100, 800, 520);
  g.lineWidth = 3; g.strokeRect(30, 30, 940, 660);
  g.strokeStyle = "#e9dcc0"; g.lineWidth = 2; g.strokeRect(112, 112, 776, 496);
  // شبكة
  g.strokeStyle = "rgba(214,178,94,.3)"; g.lineWidth = 2;
  for (let i = -8; i < 14; i++) {
    g.beginPath(); g.moveTo(100 + i * 80, 100); g.lineTo(100 + i * 80 + 520, 620); g.stroke();
    g.beginPath(); g.moveTo(100 + i * 80 + 520, 100); g.lineTo(100 + i * 80, 620); g.stroke();
  }
  // أركان
  g.fillStyle = "#1f2f55";
  [[112, 112, 0], [888, 112, Math.PI / 2], [888, 608, Math.PI], [112, 608, -Math.PI / 2]].forEach(([x, y, r]) => {
    g.save(); g.translate(x, y); g.rotate(r);
    g.beginPath(); g.moveTo(0, 0); g.lineTo(130, 0); g.arc(0, 0, 130, 0, Math.PI / 2); g.closePath(); g.fill();
    g.strokeStyle = "#d6b25e"; g.lineWidth = 3; g.beginPath(); g.arc(0, 0, 130, 0, Math.PI / 2); g.stroke();
    g.restore();
  });
  // ميدالية
  g.fillStyle = "#1f2f55"; g.beginPath(); g.ellipse(500, 360, 230, 150, 0, 0, 7); g.fill();
  g.strokeStyle = "#d6b25e"; g.lineWidth = 5; g.beginPath(); g.ellipse(500, 360, 230, 150, 0, 0, 7); g.stroke();
  g.fillStyle = "#e9dcc0"; g.beginPath(); g.ellipse(500, 360, 150, 90, 0, 0, 7); g.fill();
  g.fillStyle = "#6e1a26"; g.beginPath(); g.ellipse(500, 360, 130, 74, 0, 0, 7); g.fill();
  g.fillStyle = "#d6b25e"; g.beginPath();
  for (let i = 0; i < 16; i++) {
    const a = i * Math.PI / 8, r = i % 2 ? 24 : 62;
    g.lineTo(500 + Math.cos(a) * r * 1.5, 360 + Math.sin(a) * r);
  }
  g.closePath(); g.fill();
  g.fillStyle = "#1f2f55"; g.beginPath(); g.arc(500, 360, 14, 0, 7); g.fill();
  return texFrom(c, 1, 1, false);
}
// لوحات زيتية
function artTex(kind) {
  const w = kind === 0 ? 400 : 300, h = kind === 0 ? 260 : 400;
  const [c, g] = canvas(w, h);
  if (kind === 0) {            // منظر طبيعي
    const sk = g.createLinearGradient(0, 0, 0, 160);
    sk.addColorStop(0, "#7fb2de"); sk.addColorStop(1, "#f3e3c0");
    g.fillStyle = sk; g.fillRect(0, 0, w, h);
    g.fillStyle = "rgba(255,255,255,.85)";
    [[90, 50], [280, 35]].forEach(([x, y]) => { for (let i = 0; i < 5; i++) { g.beginPath(); g.arc(x + i * 18, y + (i % 2) * 6, 16 + (i % 3) * 5, 0, 7); g.fill(); } });
    g.fillStyle = "#f6d98a"; g.beginPath(); g.arc(320, 80, 20, 0, 7); g.fill();
    g.fillStyle = "#6f8e6b"; g.beginPath(); g.moveTo(0, 150);
    for (let x = 0; x <= w; x += 20) g.lineTo(x, 130 + Math.sin(x * .02) * 18); g.lineTo(w, h); g.lineTo(0, h); g.fill();
    g.fillStyle = "#4e7a4a"; g.beginPath(); g.moveTo(0, 185);
    for (let x = 0; x <= w; x += 20) g.lineTo(x, 170 + Math.sin(x * .03 + 2) * 14); g.lineTo(w, h); g.lineTo(0, h); g.fill();
    g.strokeStyle = "#7fb2de"; g.lineWidth = 14; g.beginPath(); g.moveTo(150, h); g.bezierCurveTo(180, 220, 120, 200, 210, 175); g.stroke();
    g.fillStyle = "#e6d8b8"; g.fillRect(290, 140, 40, 28);
    g.fillStyle = "#a5503a"; g.beginPath(); g.moveTo(284, 140); g.lineTo(310, 118); g.lineTo(336, 140); g.fill();
    g.fillStyle = "#5b3a24"; g.fillRect(58, 130, 8, 55);
    g.fillStyle = "#3f6f3a"; g.beginPath(); g.arc(62, 120, 30, 0, 7); g.fill();
  } else if (kind === 1) {     // ورود
    const bg = g.createLinearGradient(0, 0, 0, h);
    bg.addColorStop(0, "#3a2a22"); bg.addColorStop(1, "#1c1410");
    g.fillStyle = bg; g.fillRect(0, 0, w, h);
    g.fillStyle = "#6e4a2f"; g.fillRect(0, 320, w, 80);
    g.fillStyle = "#3f5f9a"; g.beginPath(); g.ellipse(150, 290, 55, 70, 0, 0, 7); g.fill();
    g.fillStyle = "#e9e2d4"; g.beginPath(); g.ellipse(150, 230, 30, 14, 0, 0, 7); g.fill();
    ["#e89aa8", "#f5d36b", "#f2f2f2", "#d6584a", "#f5b5c8", "#c9a7e8", "#f5d36b"].forEach((col, i) => {
      const a = -1.2 + i * 0.4, r = 70 + (i % 3) * 18;
      const x = 150 + Math.sin(a) * r * .9, y = 190 - Math.cos(a) * r * .75;
      g.strokeStyle = "#4a7a3f"; g.lineWidth = 3; g.beginPath(); g.moveTo(150, 230); g.lineTo(x, y); g.stroke();
      g.fillStyle = col; g.beginPath(); g.arc(x, y, 20, 0, 7); g.fill();
      g.fillStyle = "rgba(0,0,0,.15)"; g.beginPath(); g.arc(x, y, 8, 0, 7); g.fill();
    });
  } else {                     // بحر ومركب
    const sk = g.createLinearGradient(0, 0, 0, 240);
    sk.addColorStop(0, "#e8a86a"); sk.addColorStop(1, "#f7e3b4");
    g.fillStyle = sk; g.fillRect(0, 0, w, h);
    g.fillStyle = "#f6d98a"; g.beginPath(); g.arc(210, 210, 36, 0, 7); g.fill();
    const sea = g.createLinearGradient(0, 240, 0, h);
    sea.addColorStop(0, "#4f7f9a"); sea.addColorStop(1, "#1f3f5f");
    g.fillStyle = sea; g.fillRect(0, 240, w, 160);
    g.strokeStyle = "rgba(255,255,255,.35)"; g.lineWidth = 2;
    for (let i = 0; i < 12; i++) { g.beginPath(); const y = 255 + i * 12; g.moveTo(10, y); g.bezierCurveTo(80, y - 6, 140, y + 6, 290, y); g.stroke(); }
    g.fillStyle = "#4a2f1f"; g.beginPath(); g.moveTo(70, 270); g.lineTo(230, 270); g.lineTo(205, 300); g.lineTo(95, 300); g.fill();
    g.fillStyle = "#3a2418"; g.fillRect(146, 120, 5, 150);
    g.fillStyle = "#f3ead2";
    g.beginPath(); g.moveTo(144, 125); g.lineTo(144, 250); g.lineTo(95, 250); g.fill();
    g.beginPath(); g.moveTo(153, 140); g.lineTo(153, 250); g.lineTo(205, 250); g.fill();
  }
  return texFrom(c, 1, 1, false);
}
function globeTex() {
  const [c, g] = canvas(256, 128);
  g.fillStyle = "#5b86a8"; g.fillRect(0, 0, 256, 128);
  g.fillStyle = "#b9a56a";
  for (let i = 0; i < 10; i++) {
    g.beginPath(); g.ellipse(Math.random() * 256, 25 + Math.random() * 80, 14 + Math.random() * 24, 8 + Math.random() * 16, Math.random() * 3, 0, 7); g.fill();
  }
  g.fillStyle = "#6f9a5a";
  for (let i = 0; i < 6; i++) {
    g.beginPath(); g.ellipse(Math.random() * 256, 30 + Math.random() * 70, 8 + Math.random() * 14, 6 + Math.random() * 10, Math.random() * 3, 0, 7); g.fill();
  }
  return texFrom(c, 1, 1, false);
}
function skyTex(night) {
  const [c, g] = canvas(512, 512);
  const gr = g.createLinearGradient(0, 0, 0, 512);
  if (night) { gr.addColorStop(0, "#050a22"); gr.addColorStop(1, "#1d2d5e"); }
  else { gr.addColorStop(0, "#6db7ea"); gr.addColorStop(1, "#e4f4ff"); }
  g.fillStyle = gr; g.fillRect(0, 0, 512, 512);
  if (night) {
    for (let i = 0; i < 140; i++) {
      g.fillStyle = `rgba(255,255,255,${0.3 + Math.random() * 0.7})`;
      const s = Math.random() * 2 + 0.5;
      g.fillRect(Math.random() * 512, Math.random() * 330, s, s);
    }
    g.shadowColor = "#fff7d6"; g.shadowBlur = 40; g.fillStyle = "#fff7d6";
    g.beginPath(); g.arc(360, 130, 38, 0, 7); g.fill(); g.shadowBlur = 0;
  } else {
    g.fillStyle = "rgba(255,255,255,.9)";
    [[90, 110], [300, 70], [420, 170], [200, 190]].forEach(([x, y]) => {
      for (let i = 0; i < 6; i++) {
        g.beginPath(); g.arc(x + i * 22 - 55, y + Math.sin(i * 1.5) * 10, 24 + (i % 3) * 8, 0, 7); g.fill();
      }
    });
  }
  [["#7fb36a", "#4f8a45"], ["#5c9a50", "#3a6e34"]].forEach((cols, k) => {
    g.fillStyle = night ? (k ? "#08141f" : "#0d1f2e") : cols[k ? 1 : 0];
    g.beginPath(); g.moveTo(0, 512);
    for (let x = 0; x <= 512; x += 16) g.lineTo(x, 360 + k * 35 + Math.sin(x * 0.012 + k * 2) * 25);
    g.lineTo(512, 512); g.fill();
  });
  return texFrom(c, 1, 1, false);
}
const skyDay = skyTex(false), skyNight = skyTex(true);
/* =====================================================
   الغرفة
===================================================== */
const W = 10, H = 3.6, D = 10;
const backG  = group(0, 0, -5, 0);
const leftG  = group(-5, 0, 0, Math.PI / 2);
const rightG = group(5, 0, 0, -Math.PI / 2);
// الأرضية
const floorTex = {
  mahogany: parquetTex(18, 45, 30), oak: parquetTex(32, 45, 52),
  walnut: parquetTex(25, 25, 20), marble: marbleTex()
};
const floorMat = new THREE.MeshStandardMaterial({ map: floorTex.mahogany, roughness: 0.45 });
const floor = new THREE.Mesh(new THREE.PlaneGeometry(W, D), floorMat);
floor.rotation.x = -Math.PI / 2;
floor.receiveShadow = true;
scene.add(floor);
// ورق الحيطان
const damask = damaskTex();
function wallPiece(g, w, h, cx, cy, list, cast) {
  const t = damask.clone();
  t.needsUpdate = true;
  t.repeat.set(w / 2, h / 2);
  const m = new THREE.MeshStandardMaterial({ color: DEF.wall, map: t, roughness: 0.9 });
  list.push(m);
  const mesh = new THREE.Mesh(new THREE.PlaneGeometry(w, h), m);
  mesh.position.set(cx, cy, 0);
  mesh.receiveShadow = !cast;
  mesh.castShadow = !!cast;
  g.add(mesh);
}
wallPiece(backG, 10, H, 0, H / 2, papers.back);
wallPiece(leftG, 10, H, 0, H / 2, papers.side);
// الحائط الأيمن بفتحة الشباك (x من -3.2 إلى -1.2)
wallPiece(rightG, 1.8, H, -4.1, H / 2, papers.side, true);
wallPiece(rightG, 6.2, H, 1.9, H / 2, papers.side, true);
wallPiece(rightG, 2, 1.2, -2.2, 0.6, papers.side, true);
wallPiece(rightG, 2, 0.8, -2.2, 3.2, papers.side, true);
// السقف
const ceil = new THREE.Mesh(new THREE.PlaneGeometry(W, D), trimMat);
ceil.rotation.x = Math.PI / 2;
ceil.position.y = H;
ceil.receiveShadow = true;
scene.add(ceil);
[[8, 0.1, 0.1, 0, -4], [8, 0.1, 0.1, 0, 4]].forEach(([w, h, d, x, z]) => box(w, h, d, trimMat, x, H - 0.05, z));
[-4, 4].forEach(x => box(0.1, 0.1, 8, trimMat, x, H - 0.05, 0));
// كرانيش
[backG, leftG, rightG].forEach(g => {
  box(10, 0.16, 0.12, trimMat, 0, H - 0.08, 0.06, g);
  box(10, 0.08, 0.2, trimMat, 0, H - 0.04, 0.1, g);
});
// بانوهات خشبية
function wainscot(g, a, b) {
  const len = b - a, cx = (a + b) / 2;
  box(len, 1.0, 0.03, trimMat, cx, 0.5, 0.015, g);
  box(len, 0.16, 0.06, trimMat, cx, 0.08, 0.03, g);
  box(len, 0.07, 0.08, trimMat, cx, 1.04, 0.04, g);
  const n = Math.max(1, Math.round(len / 0.95)), sl = len / n;
  for (let i = 0; i < n; i++) {
    const x = a + (i + 0.5) * sl;
    box(sl - 0.22, 0.62, 0.02, trimMat, x, 0.55, 0.04, g);
    box(sl - 0.34, 0.5, 0.012, trim2, x, 0.55, 0.052, g);
  }
}
wainscot(backG, -5, 5);
wainscot(leftG, -1.25, 5);
wainscot(leftG, -5, -2.35);
wainscot(rightG, -5, 5);
/* =====================================================
   الشباك والستائر
===================================================== */
const skyMat = new THREE.MeshBasicMaterial({ map: skyDay });
const sky = new THREE.Mesh(new THREE.PlaneGeometry(10, 10), skyMat);
sky.position.set(-2.2, 4.2, -0.9);
rightG.add(sky);
const win = group(-2.2, 0, 0, 0, rightG);
box(0.1, 1.75, 0.16, trimMat, -1.05, 2.0, 0.04, win);
box(0.1, 1.75, 0.16, trimMat, 1.05, 2.0, 0.04, win);
box(2.2, 0.1, 0.16, trimMat, 0, 2.85, 0.04, win);
box(2.4, 0.06, 0.3, trimMat, 0, 1.17, 0.12, win);
box(2.4, 0.1, 0.2, trimMat, 0, 2.97, 0.06, win);
box(2.2, 0.06, 0.24, trimMat, 0, 3.05, 0.06, win);
[-0.5, 0, 0.5].forEach(x => box(0.04, 1.6, 0.06, trimMat, x, 2.0, 0, win));
[1.73, 2.27].forEach(y => box(2.0, 0.04, 0.06, trimMat, 0, y, 0, win));
const glass = new THREE.Mesh(
  new THREE.PlaneGeometry(2.0, 1.6),
  new THREE.MeshBasicMaterial({ color: 0xcfe8ff, transparent: true, opacity: 0.1, depthWrite: false })
);
glass.position.set(0, 2.0, 0.01);
win.add(glass);
// ستائر طويلة
const cur = group(-2.2, 0, 0.18, 0, rightG);
box(4.1, 0.3, 0.16, curB, 0, 3.17, 0.04, cur);
box(4.14, 0.04, 0.18, gold, 0, 3.0, 0.04, cur);
for (let i = 0; i < 14; i++) box(0.05, 0.1, 0.03, gold, -2.0 + i * 0.307, 2.96, 0.14, cur);
[-1, 1].forEach(side => {
  for (let i = 0; i < 9; i++) {
    const x = side * (1.18 + i * 0.085);
    box(0.09, 2.95, 0.05, i % 2 ? curB : curA, x, 1.5, 0.02 + (i % 2) * 0.05, cur);
  }
  box(0.8, 0.05, 0.14, gold, side * 1.55, 1.45, 0.14, cur);
  cyl(0.012, 0.012, 0.18, gold, side * 1.55, 1.34, 0.18, cur, 6);
  sph(0.035, gold, side * 1.55, 1.2, 0.18, cur, 1, 1.4, 1);
});
const sheer = new THREE.Mesh(
  new THREE.PlaneGeometry(2.0, 1.7),
  new THREE.MeshBasicMaterial({ color: 0xffffff, transparent: true, opacity: 0.1, depthWrite: false })
);
sheer.position.set(0, 2.0, 0.1);
cur.add(sheer);
/* =====================================================
   الباب
===================================================== */
const door = group(-1.8, 0, 0, 0, leftG);
const doorMat = mat(0xeee7d6), doorPanel = mat(0xe0d6bf);
box(1.0, 2.2, 0.06, doorMat, 0, 1.1, 0.04, door);
[[0.5, 0.62], [1.2, 0.5], [1.85, 0.3]].forEach(([y, h]) =>
  [-0.22, 0.22].forEach(x => box(0.36, h, 0.02, doorPanel, x, y, 0.08, door)));
box(0.1, 2.3, 0.1, trimMat, -0.55, 1.15, 0.05, door);
box(0.1, 2.3, 0.1, trimMat, 0.55, 1.15, 0.05, door);
box(1.3, 0.14, 0.12, trimMat, 0, 2.3, 0.06, door);
box(1.44, 0.07, 0.17, trimMat, 0, 2.4, 0.08, door);
extr(archShape(0.4, 0, 0.18), 0.05, trimMat, 0, 2.44, 0.03, door, 0.01);
box(0.07, 0.22, 0.012, gold, 0.38, 1.0, 0.1, door);
sph(0.035, gold, 0.38, 1.0, 0.13, door);
/* =====================================================
   الساعة الجدّية ⏰
===================================================== */
const clk = group(-3.6, 0, 0.27, 0, leftG);
box(0.7, 0.08, 0.5, woodDark, 0, 0.04, 0, clk);
box(0.62, 0.5, 0.46, woodMat, 0, 0.33, 0, clk);
box(0.5, 0.3, 0.012, woodLt, 0, 0.33, 0.236, clk);
box(0.46, 1.15, 0.03, woodMat, 0, 1.125, -0.19, clk);
[-0.21, 0.21].forEach(x => box(0.04, 1.15, 0.4, woodMat, x, 1.125, 0, clk));
box(0.46, 0.08, 0.04, woodMat, 0, 0.62, 0.19, clk);
box(0.46, 0.08, 0.04, woodMat, 0, 1.66, 0.19, clk);
box(0.34, 0.95, 0.01, 0x1c120a, 0, 1.14, -0.16, clk);
box(0.34, 0.95, 0.008, 0x88aacc, 0, 1.14, 0.2, clk, { transparent: true, opacity: 0.12, roughness: 0.1 });
box(0.58, 0.66, 0.44, woodMat, 0, 2.03, 0, clk);
box(0.66, 0.06, 0.5, woodDark, 0, 2.39, 0, clk);
extr(archShape(0.31, 0.0, 0.24), 0.4, woodMat, 0, 2.42, -0.2, clk, 0.01);
sph(0.04, gold, 0, 2.7, 0, clk);
cone(0.03, 0.1, gold, 0, 2.78, 0, clk, 8);
[-0.27, 0.27].forEach(x => lathe([[0.001, 0], [0.03, 0], [0.025, 0.1], [0.02, 0.5], [0.03, 0.6], [0.001, 0.6]], gold, x, 1.73, 0.23, clk));
const cf = group(0, 2.03, 0.225, 0, clk);
cyl(0.215, 0.215, 0.015, 0xfaf3e0, 0, 0, 0, cf, 48).rotation.x = Math.PI / 2;
const bez = new THREE.Mesh(new THREE.TorusGeometry(0.215, 0.014, 8, 48), gold);
cf.add(bez);
for (let i = 0; i < 12; i++) {
  const a = i * Math.PI / 6;
  const t = box(0.012, i % 3 === 0 ? 0.04 : 0.025, 0.004, 0x222222, Math.sin(a) * 0.17, Math.cos(a) * 0.17, 0.01, cf);
  t.rotation.z = -a;
}
function mkHand(parent, len, w, color, z) {
  const p = new THREE.Group();
  p.position.z = z;
  box(w, len, 0.005, color, 0, len / 2 - 0.02, 0, p);
  parent.add(p);
  return p;
}
const hHour = mkHand(cf, 0.11, 0.02, 0x222222, 0.012);
const hMin  = mkHand(cf, 0.16, 0.012, 0x222222, 0.016);
const hSec  = mkHand(cf, 0.17, 0.005, 0xc0392b, 0.02);
const pend = group(0, 1.62, 0.0, 0, clk);
box(0.012, 0.78, 0.008, gold, 0, -0.39, 0, pend);
cyl(0.075, 0.075, 0.015, gold, 0, -0.8, 0, pend, 28).rotation.x = Math.PI / 2;
/* =====================================================
   المدفأة 🔥
===================================================== */
const fp = group(0, 0, 0, 0, leftG);
box(2.1, 0.06, 0.75, marbleMat, 0, 0.03, 0.47, fp);
[-0.78, 0.78].forEach(x => {
  box(0.3, 1.2, 0.3, marbleMat, x, 0.66, 0.24, fp);
  box(0.36, 0.08, 0.36, marbleMat, x, 0.1, 0.24, fp);
  box(0.36, 0.08, 0.36, marbleMat, x, 1.28, 0.24, fp);
});
box(2.0, 0.2, 0.32, marbleMat, 0, 1.3, 0.25, fp);
box(1.5, 0.03, 0.02, gold, 0, 1.3, 0.42, fp);
box(2.3, 0.08, 0.46, marbleMat, 0, 1.44, 0.3, fp);
box(1.26, 1.1, 0.04, 0x120d0a, 0, 0.61, 0.11, fp);
[-0.62, 0.62].forEach(x => box(0.04, 1.1, 0.26, 0x1b1410, x, 0.61, 0.24, fp));
box(1.26, 0.04, 0.26, 0x1b1410, 0, 1.16, 0.24, fp);
const iron = mat(0x1f1f22, { metalness: 0.5, roughness: 0.5 });
box(0.9, 0.03, 0.03, iron, 0, 0.3, 0.42, fp);
[-0.4, 0.4].forEach(x => { box(0.03, 0.3, 0.03, iron, x, 0.2, 0.42, fp); sph(0.03, iron, x, 0.37, 0.42, fp); });
const emberMat = new THREE.MeshStandardMaterial({ color: 0x2a1008, emissive: 0xff4a10, emissiveIntensity: 1.3 });
box(0.9, 0.05, 0.3, emberMat, 0, 0.09, 0.28, fp);
[[-0.1, 0.17, 0.3, 0.1], [0.05, 0.17, 0.2, -0.05], [0, 0.26, 0.26, 0.2]].forEach(([x, y, z, r]) => {
  const lg = cyl(0.07, 0.07, 0.8, 0x4a2c17, x, y, z, fp, 12);
  lg.rotation.z = Math.PI / 2; lg.rotation.y = r;
});
const fireG = new THREE.Group();
fp.add(fireG);
const flames = [];
const flOut = new THREE.MeshBasicMaterial({ color: 0xff6a1a, transparent: true, opacity: 0.85 });
const flIn  = new THREE.MeshBasicMaterial({ color: 0xffd35a, transparent: true, opacity: 0.9 });
[[-0.3, 0.3, 0.45], [-0.1, 0.25, 0.55], [0.12, 0.3, 0.5], [0.32, 0.22, 0.4], [0, 0.18, 0.6]].forEach(([x, z, h], i) => {
  const m = new THREE.Mesh(new THREE.ConeGeometry(0.1, h, 10), flOut);
  m.position.set(x, 0.25 + h / 2, z); fireG.add(m);
  flames.push({ m, y0: m.position.y, h, ph: i * 1.7 });
});
[[-0.18, 0.3, 0.28], [0.1, 0.27, 0.34], [0.25, 0.25, 0.26], [0, 0.2, 0.38]].forEach(([x, z, h], i) => {
  const m = new THREE.Mesh(new THREE.ConeGeometry(0.06, h, 10), flIn);
  m.position.set(x, 0.25 + h / 2, z); fireG.add(m);
  flames.push({ m, y0: m.position.y, h, ph: i * 2.3 + 1 });
});
const fireLight = new THREE.PointLight(0xff7a30, 6, 8, 2);
fireLight.position.set(0, 0.5, 0.5);
fp.add(fireLight);
// المراية فوق المدفأة
box(1.34, 1.14, 0.06, gold, 0, 2.28, 0.09, fp);
box(1.16, 0.96, 0.02, mirrorMat, 0, 2.28, 0.13, fp);
extr(archShape(0.5, 0, 0.26), 0.05, gold, 0, 2.85, 0.07, fp, 0.01);
sph(0.05, gold, 0, 3.15, 0.1, fp);
/* =====================================================
   دوال ديكور مشتركة
===================================================== */
const flameMat = glow(0xffc060, 3);
function candlestick(p, x, y, z, s = 1) {
  lathe([[0.001, 0], [0.05, 0], [0.05, 0.015], [0.02, 0.04], [0.015, 0.1], [0.03, 0.13], [0.015, 0.16], [0.03, 0.19], [0.001, 0.19]].map(([r, h]) => [r * s, h * s]), gold, x, y, z, p);
  cyl(0.014 * s, 0.014 * s, 0.12 * s, cream, x, y + 0.25 * s, z, p, 10);
  sph(0.011, flameMat, x, y + 0.335 * s, z, p, 1, 2, 1);
}
function flowers(p, x, y, z, s = 1) {
  const cols = [0xe89aa8, 0xf5d36b, 0xf2f2f2, 0xd6584a, 0xf5b5c8, 0xc9a7e8, 0xe89aa8];
  for (let i = 0; i < 7; i++) {
    const a = i * 0.9, r = 0.03 + (i % 3) * 0.015;
    const x1 = x + Math.cos(a) * r * s, z1 = z + Math.sin(a) * r * s, y1 = y + (0.12 + (i % 3) * 0.04) * s;
    sph(0.028 * s, cols[i], x1, y1, z1, p);
    const st = cyl(0.003, 0.003, 0.15 * s, 0x4a7a3f, x1 * 0.5 + x * 0.5, y + 0.06 * s, z1 * 0.5 + z * 0.5, p, 5);
    st.castShadow = false;
  }
  sph(0.05 * s, 0x4f8a45, x, y + 0.08 * s, z, p, 1.2, 0.6, 1.2);
}
function vase(p, x, y, z, s = 1, m = porcelain) {
  lathe([[0.001, 0], [0.04, 0], [0.07, 0.07], [0.075, 0.14], [0.04, 0.22], [0.03, 0.27], [0.05, 0.31], [0.04, 0.31]].map(([r, h]) => [r * s, h * s]), m, x, y, z, p);
}
function succulent(p, x, y, z) {
  cyl(0.05, 0.04, 0.07, trim2, x, y + 0.035, z, p, 14);
  sph(0.05, 0x5f8f5a, x, y + 0.1, z, p, 1, 0.8, 1);
  for (let i = 0; i < 5; i++) {
    const a = i * 1.26;
    sph(0.025, 0x74a56b, x + Math.cos(a) * 0.045, y + 0.1, z + Math.sin(a) * 0.045, p, 1, 1.6, 0.6);
  }
}
function books(p, x, y, z, n, ry = 0) {
  const g = group(x, y, z, ry, p);
  const cols = [0x7a2230, 0x2f4b7c, 0x3d6149, 0xc9a24d, 0x3b2a20];
  let h = 0;
  for (let i = 0; i < n; i++) {
    const th = 0.035 + ((i * 7) % 3) * 0.012;
    box(0.24 - ((i * 3) % 4) * 0.012, th, 0.17, cols[i % 5], ((i * 5) % 3 - 1) * 0.01, h + th / 2, 0, g);
    box(0.236, th * 0.5, 0.005, gold, 0, h + th / 2, 0.087, g);
    h += th;
  }
}
function tableLamp(p, x, y, z) {
  const g = group(x, y, z, 0, p);
  lathe([[0.001, 0], [0.05, 0], [0.09, 0.05], [0.1, 0.12], [0.08, 0.2], [0.04, 0.24], [0.03, 0.27], [0.001, 0.27]], porcelain, 0, 0, 0, g);
  lathe([[0.001, 0], [0.09, 0.0], [0.1, 0.1], [0.07, 0.18], [0.001, 0.18]].map(([r, h]) => [r * 0.9, h * 0.0 + h * 0.0 + h * 0.3]), bluePorc, 0, 0.04, 0, g);
  cyl(0.012, 0.012, 0.16, gold, 0, 0.35, 0, g, 8);
  const shade = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.18, 0.22, 28, 1, true), glow(0xffc888, 1));
  shade.position.y = 0.47;
  g.add(shade);
  sph(0.035, glow(0xffe0a8, 2), 0, 0.42, 0, g);
  plight(0, 0.44, 0, 10, g);
}
function artFrame(g, x, y, w, h, kind) {
  box(w + 0.16, h + 0.16, 0.05, gold, x, y, 0.025, g);
  box(w + 0.09, h + 0.09, 0.06, goldDark, x, y, 0.03, g);
  box(w + 0.04, h + 0.04, 0.065, gold, x, y, 0.0325, g);
  const p = new THREE.Mesh(new THREE.PlaneGeometry(w, h), new THREE.MeshStandardMaterial({ map: artTex(kind), roughness: 0.9 }));
  p.position.set(x, y, 0.067);
  g.add(p);
  [[-1, -1], [1, -1], [-1, 1], [1, 1]].forEach(([a, b]) => sph(0.04, gold, x + a * (w / 2 + 0.07), y + b * (h / 2 + 0.07), 0.07, g));
}
function sconce(g, x, y) {
  box(0.12, 0.3, 0.03, gold, x, y, 0.1, g);
  tube([[x, y - 0.05, 0.11], [x, y - 0.14, 0.2], [x, y - 0.1, 0.3]], 0.012, gold, g);
  cyl(0.04, 0.025, 0.04, gold, x, y - 0.1, 0.3, g, 12);
  cyl(0.015, 0.015, 0.13, cream, x, y - 0.02, 0.3, g, 10);
  sph(0.012, flameMat, x, y + 0.07, 0.3, g, 1, 2, 1);
}
/* =====================================================
   السرير ذو الأعمدة الأربعة
===================================================== */
const bed = group(0, 0, 0);
// القاعدة
box(2.3, 0.3, 2.45, woodMat, 0, 0.3, -3.68, bed);
box(2.34, 0.04, 2.49, woodDark, 0, 0.16, -3.68, bed);
box(2.34, 0.04, 2.49, woodDark, 0, 0.45, -3.68, bed);
[[-1.1, -2.55], [1.1, -2.55], [-1.1, -4.8], [1.1, -4.8]].forEach(([x, z]) => sph(0.07, woodDark, x, 0.07, z, bed, 1, 0.9, 1));
// الأعمدة المخروطة
const postProfile = [[0.001, 0], [0.08, 0], [0.08, 0.08], [0.06, 0.12], [0.065, 0.3], [0.1, 0.4], [0.055, 0.5], [0.045, 1.0], [0.07, 1.1], [0.05, 1.2],
  [0.045, 1.9], [0.065, 2.0], [0.08, 2.08], [0.055, 2.18], [0.045, 2.45], [0.07, 2.5], [0.001, 2.5]];
[[-1.15, -4.85], [1.15, -4.85], [-1.15, -2.5], [1.15, -2.5]].forEach(([x, z]) => {
  lathe(postProfile, woodMat, x, 0, z, bed);
  sph(0.06, gold, x, 2.58, z, bed);
  cone(0.03, 0.1, gold, x, 2.68, z, bed, 8);
});
// الكانوبي
[-4.85, -2.5].forEach(z => box(2.4, 0.07, 0.07, woodMat, 0, 2.46, z, bed));
[-1.15, 1.15].forEach(x => box(0.07, 0.07, 2.4, woodMat, x, 2.46, -3.675, bed));
const canTop = new THREE.Mesh(new THREE.PlaneGeometry(2.3, 2.35),
  new THREE.MeshBasicMaterial({ color: 0xffffff, transparent: true, opacity: 0.3, depthWrite: false, side: THREE.DoubleSide }));
canTop.rotation.x = -Math.PI / 2; canTop.position.set(0, 2.48, -3.675); bed.add(canTop);
// البلمبر
box(2.4, 0.26, 0.04, curB, 0, 2.3, -2.5, bed);
box(2.4, 0.26, 0.04, curB, 0, 2.3, -4.85, bed);
[-1.15, 1.15].forEach(x => box(0.04, 0.26, 2.4, curB, x, 2.3, -3.675, bed));
box(2.4, 0.025, 0.05, gold, 0, 2.16, -2.5, bed);
[-1.15, 1.15].forEach(x => box(0.05, 0.025, 2.4, gold, x, 2.16, -3.675, bed));
for (let i = 0; i < 13; i++) sph(0.018, gold, -1.1 + i * 0.1833, 2.12, -2.5, bed, 1, 1.5, 1);
// الستائر المعقودة عند الأعمدة
[[-1.15, -4.85, -1], [1.15, -4.85, 1], [-1.15, -2.5, -1], [1.15, -2.5, 1]].forEach(([px, pz, s]) => {
  for (let i = 0; i < 6; i++) {
    const h = 2.0 - i * 0.04;
    box(0.045, h, 0.05, i % 2 ? curB : curA, px + s * (0.1 + i * 0.04), 0.45 + h / 2, pz + (i % 2) * 0.025, bed);
  }
  const rg = new THREE.Mesh(new THREE.TorusGeometry(0.16, 0.014, 8, 20), gold);
  rg.position.set(px + s * 0.19, 1.2, pz); rg.rotation.x = Math.PI / 2; rg.scale.set(1.2, 0.5, 1); bed.add(rg);
  cyl(0.008, 0.008, 0.14, gold, px + s * 0.19, 1.08, pz + 0.06, bed, 6);
  sph(0.03, gold, px + s * 0.19, 0.98, pz + 0.06, bed, 1, 1.4, 1);
});
// الراس المقوّس والتنجيد
extr(archShape(1.12, 1.5, 2.05), 0.1, woodMat, 0, 0.3, -4.91, bed, 0.02);
extr(archShape(0.95, 1.35, 1.8), 0.06, bedHead, 0, 0.45, -4.81, bed, 0.015);
for (let r = 0; r < 7; r++) {
  const yy = 0.62 + r * 0.17;
  for (let c = -3; c <= 3; c++) {
    const x = c * 0.3 + (r % 2) * 0.15 - (r % 2 ? 0 : 0);
    const lim = 1.35 + 0.45 * (1 - Math.pow(Math.abs(x) / 0.95, 2)) * 0.8 - 0.12;
    if (Math.abs(x) <= 0.85 && yy <= lim) sph(0.022, gold, x, 0.45 + yy, -4.73, bed);
  }
}
sph(0.07, gold, 0, 2.43, -4.86, bed);
// المرتبة واللحاف
rbox(2.1, 0.28, 2.2, 0.06, 0xfaf7f0, 0, 0.59, -3.72, bed);
rbox(2.2, 0.14, 1.55, 0.05, bedTop, 0, 0.78, -3.1, bed);
box(0.06, 0.36, 1.55, bedSide, -1.1, 0.6, -3.1, bed);
box(0.06, 0.36, 1.55, bedSide, 1.1, 0.6, -3.1, bed);
box(2.2, 0.36, 0.06, bedSide, 0, 0.6, -2.33, bed);
rbox(2.12, 0.05, 0.5, 0.02, 0xfaf7f0, 0, 0.87, -3.93, bed);
const runnerMat = mat(0xb8913a, { roughness: 0.6 });
rbox(2.24, 0.05, 0.5, 0.02, runnerMat, 0, 0.88, -2.75, bed);
for (let i = 0; i < 4; i++) box(2.25, 0.052, 0.02, gold, 0, 0.885, -2.9 + i * 0.1, bed);
for (let i = 0; i < 14; i++) cyl(0.008, 0.008, 0.1, gold, -1.04 + i * 0.16, 0.8, -2.27, bed, 6);
// المخدات
[-0.58, 0.58].forEach(x => rbox(0.62, 0.62, 0.18, 0.07, 0xfaf7f0, x, 1.04, -4.66, bed).rotation.x = -0.22);
[-0.5, 0.5].forEach(x => rbox(0.8, 0.46, 0.16, 0.07, trim2, x, 0.95, -4.4, bed).rotation.x = -0.35);
rbox(0.4, 0.3, 0.1, 0.05, runnerMat, 0, 0.96, -4.2, bed).rotation.x = -0.5;
[-0.58, 0.58].forEach(x => box(0.5, 0.5, 0.012, gold, x, 1.04, -4.565, bed).rotation.x = -0.22);
// سجادة فارسي
const rugMat = new THREE.MeshStandardMaterial({ map: rugTex(), roughness: 1 });
const rug = new THREE.Mesh(new THREE.PlaneGeometry(5, 3.6), rugMat);
rug.rotation.x = -Math.PI / 2;
rug.position.set(0, 0.012, -2.5);
rug.receiveShadow = true;
scene.add(rug);
// أوتومان قدام السرير
const bench = group(0, 0, -1.85);
rbox(1.7, 0.22, 0.5, 0.05, velvetA, 0, 0.4, 0, bench);
box(1.74, 0.03, 0.54, gold, 0, 0.27, 0, bench);
[[-0.78, -0.2], [0.78, -0.2], [-0.78, 0.2], [0.78, 0.2]].forEach(([x, z]) =>
  lathe([[0.001, 0], [0.025, 0], [0.04, 0.06], [0.025, 0.15], [0.035, 0.25], [0.001, 0.25]], woodMat, x, 0, z, bench));
for (let i = 0; i < 4; i++) sph(0.02, gold, -0.6 + i * 0.4, 0.515, 0, bench);
rbox(0.5, 0.06, 0.3, 0.03, 0xd9b8a8, -0.45, 0.54, 0, bench).rotation.y = 0.2;
// شباشب
[[-1.5, -1.5, 0.2], [-1.35, -1.55, -0.1]].forEach(([x, z, r]) => {
  rbox(0.12, 0.05, 0.28, 0.02, 0xe8c9b0, x, 0.05, z).rotation.y = r;
});
/* =====================================================
   الكوميدينو
===================================================== */
function nightstand(x) {
  const g = group(x, 0, -4.62);
  [[-0.24, -0.18], [0.24, -0.18], [-0.24, 0.18], [0.24, 0.18]].forEach(([a, b]) =>
    lathe([[0.001, 0], [0.02, 0], [0.03, 0.06], [0.022, 0.14], [0.035, 0.22], [0.04, 0.25], [0.001, 0.25]], woodDark, a, 0, b, g));
  box(0.56, 0.5, 0.42, woodMat, 0, 0.5, 0, g);
  box(0.66, 0.035, 0.5, marbleMat, 0, 0.7675, 0, g);
  [0.6, 0.38].forEach(y => {
    box(0.46, 0.17, 0.02, woodLt, 0, y, 0.21, g);
    box(0.38, 0.1, 0.012, woodMat, 0, y, 0.225, g);
    sph(0.02, gold, 0, y, 0.245, g);
  });
  return g;
}
const nsL = nightstand(-1.85);
tableLamp(nsL, 0.13, 0.785, -0.05);
books(nsL, -0.14, 0.785, 0.04, 4, 0.2);
vase(nsL, -0.2, 0.9, 0.12, 0.35);
const nsR = nightstand(1.85);
tableLamp(nsR, -0.13, 0.785, -0.05);
flowers(nsR, 0.15, 0.785, 0.08, 0.8);
cyl(0.045, 0.045, 0.02, gold, 0.12, 0.8, 0.17, nsR, 18);
/* =====================================================
   الأرمواه (الدولاب)
===================================================== */
const arm = group(2.5, 0, 0.46, 0, leftG);
box(2.34, 0.14, 0.76, woodDark, 0, 0.2, 0, arm);
[-1.05, 1.05].forEach(x => [-0.3, 0.3].forEach(z => sph(0.09, woodDark, x, 0.09, z, arm, 1, 0.9, 1)));
box(2.3, 2.2, 0.74, woodMat, 0, 1.37, 0, arm);
box(2.46, 0.12, 0.82, woodDark, 0, 2.53, 0, arm);
box(2.52, 0.08, 0.86, woodMat, 0, 2.63, 0, arm);
extr(archShape(0.8, 0.02, 0.38), 0.08, woodDark, 0, 2.67, 0.3, arm, 0.01);
sph(0.06, gold, 0, 3.1, 0.34, arm);
[-0.78, 0.78].forEach((x, i) => {
  box(0.76, 2.0, 0.03, woodLt, x, 1.37, 0.385, arm);
  box(0.58, 0.85, 0.015, woodMat, x, 1.85, 0.4, arm);
  box(0.58, 0.7, 0.015, woodMat, x, 0.9, 0.4, arm);
  sph(0.03, gold, i ? 0.5 : -0.5, 1.3, 0.43, arm);
});
box(0.76, 2.0, 0.03, woodLt, 0, 1.37, 0.385, arm);
box(0.62, 1.7, 0.02, mirrorMat, 0, 1.4, 0.405, arm);
box(0.68, 0.04, 0.025, gold, 0, 2.27, 0.41, arm);
box(0.68, 0.04, 0.025, gold, 0, 0.53, 0.41, arm);
[-0.33, 0.33].forEach(x => box(0.04, 1.78, 0.025, gold, x, 1.4, 0.41, arm));
box(0.04, 0.1, 0.02, gold, 0, 1.0, 0.43, arm);
// فوق الأرمواه
cyl(0.25, 0.25, 0.2, 0xd9c7a0, -0.7, 2.77, 0.05, arm, 28);
cyl(0.27, 0.27, 0.05, 0xc9b78e, -0.7, 2.9, 0.05, arm, 28);
vase(arm, 0.25, 2.67, 0.05, 1.2, bluePorc);
vase(arm, 0.75, 2.67, 0.05, 1.0, bluePorc);
// سلة غسيل
const hamper = group(-4.3, 0, -0.9);
cyl(0.28, 0.24, 0.6, 0xc9a46a, 0, 0.3, 0, hamper, 24);
cyl(0.25, 0.25, 0.04, 0xb58d55, 0, 0.62, 0, hamper, 24);
/* =====================================================
   التسريحة
===================================================== */
const vn = group(1.5, 0, 0.3, 0, rightG);
[[-0.62, -0.18], [0.62, -0.18], [-0.62, 0.18], [0.62, 0.18]].forEach(([x, z]) =>
  lathe([[0.001, 0], [0.02, 0], [0.03, 0.08], [0.025, 0.3], [0.04, 0.5], [0.05, 0.62], [0.045, 0.74], [0.001, 0.74]], woodMat, x, 0, z, vn));
box(1.34, 0.14, 0.46, woodMat, 0, 0.66, 0, vn);
box(1.46, 0.05, 0.54, woodLt, 0, 0.765, 0, vn);
box(1.5, 0.015, 0.56, gold, 0, 0.7925, 0, vn);
box(0.5, 0.1, 0.02, woodLt, 0, 0.66, 0.235, vn);
sph(0.02, gold, 0, 0.66, 0.255, vn);
[-0.45, 0.45].forEach(x => { box(0.28, 0.1, 0.02, woodLt, x, 0.66, 0.235, vn); sph(0.018, gold, x, 0.66, 0.255, vn); });
// مراية بيضاوية
const vm = cyl(0.4, 0.4, 0.02, mirrorMat, 0, 1.85, -0.2, vn, 48);
vm.rotation.x = Math.PI / 2; vm.scale.set(1, 1, 1.3);
const vmf = new THREE.Mesh(new THREE.TorusGeometry(0.42, 0.045, 10, 48), gold);
vmf.position.set(0, 1.85, -0.2); vmf.scale.y = 1.3; vmf.castShadow = true; vn.add(vmf);
sph(0.06, gold, 0, 2.43, -0.2, vn);
// أدوات الزينة
cyl(0.3, 0.3, 0.015, gold, -0.2, 0.8, 0.02, vn, 32).scale.set(1, 1, 0.6);
lathe([[0.001, 0], [0.04, 0], [0.04, 0.1], [0.015, 0.14], [0.015, 0.17], [0.001, 0.17]], mat(0xe8b7d4, { roughness: 0.2 }), -0.3, 0.81, 0.0, vn);
lathe([[0.001, 0], [0.03, 0], [0.03, 0.12], [0.012, 0.16], [0.001, 0.16]], mat(0xb7d8e8, { roughness: 0.2 }), -0.15, 0.81, 0.02, vn);
cyl(0.05, 0.05, 0.04, porcelain, -0.05, 0.82, 0.05, vn, 18);
rbox(0.3, 0.12, 0.2, 0.03, woodDark, 0.15, 0.85, 0.0, vn);
box(0.32, 0.015, 0.22, gold, 0.15, 0.91, 0.0, vn);
candlestick(vn, -0.62, 0.79, -0.1);
candlestick(vn, 0.62, 0.79, -0.1);
vase(vn, 0.4, 0.79, 0.12, 0.6);
// كرسي التسريحة
const stool = group(0, 0, 0.8, 0.3, vn);
[[-0.17, -0.17], [0.17, -0.17], [-0.17, 0.17], [0.17, 0.17]].forEach(([x, z]) =>
  lathe([[0.001, 0], [0.02, 0], [0.03, 0.07], [0.02, 0.2], [0.03, 0.34], [0.001, 0.34]], woodMat, x, 0, z, stool));
cyl(0.27, 0.27, 0.08, velvetA, 0, 0.38, 0, stool, 32);
cyl(0.28, 0.28, 0.02, gold, 0, 0.34, 0, stool, 32);
cyl(0.25, 0.27, 0.05, velvetB, 0, 0.44, 0, stool, 32);
sph(0.025, gold, 0, 0.47, 0, stool);
/* =====================================================
   الكرسي ذو الجناحين وترابيزة الشاي
===================================================== */
const armc = group(3.75, 0, -3.85, -1.25);
[[-0.38, -0.34], [0.38, -0.34], [-0.38, 0.36], [0.38, 0.36]].forEach(([a, b]) =>
  lathe([[0.001, 0], [0.025, 0], [0.04, 0.05], [0.025, 0.14], [0.03, 0.18], [0.001, 0.18]], woodMat, a, 0, b, armc));
rbox(0.9, 0.28, 0.85, 0.05, velvetA, 0, 0.32, 0.02, armc);
rbox(0.72, 0.14, 0.7, 0.06, velvetB, 0, 0.53, 0.08, armc);
rbox(0.9, 1.0, 0.2, 0.08, velvetA, 0, 0.88, -0.33, armc);
[-0.43, 0.43].forEach(x => rbox(0.14, 0.6, 0.55, 0.06, velvetA, x, 0.98, -0.1, armc));
[-0.5, 0.5].forEach(x => {
  rbox(0.14, 0.3, 0.8, 0.05, velvetA, x, 0.55, 0.05, armc);
  cyl(0.075, 0.075, 0.78, velvetA, x, 0.72, 0.05, armc, 16).rotation.x = Math.PI / 2;
});
for (let i = 0; i < 11; i++) sph(0.013, gold, -0.4 + i * 0.08, 0.28, 0.45, armc);
rbox(0.38, 0.38, 0.1, 0.05, runnerMat, 0.2, 0.82, -0.18, armc).rotation.x = -0.3;
rbox(0.5, 0.04, 0.3, 0.02, trim2, -0.5, 0.78, 0.15, armc).rotation.z = 0.2;
const tea = group(2.8, 0, -3.35);
lathe([[0.001, 0], [0.16, 0], [0.16, 0.03], [0.05, 0.08], [0.035, 0.3], [0.06, 0.4], [0.07, 0.55], [0.001, 0.55]], woodMat, 0, 0, 0, tea);
cyl(0.32, 0.32, 0.035, marbleMat, 0, 0.5675, 0, tea, 36);
cyl(0.33, 0.33, 0.015, gold, 0, 0.545, 0, tea, 36);
lathe([[0.001, 0], [0.06, 0], [0.05, 0.005], [0.025, 0.03], [0.04, 0.06], [0.001, 0.06]], porcelain, -0.1, 0.585, 0.05, tea);
cyl(0.08, 0.08, 0.008, porcelain, -0.1, 0.59, 0.05, tea, 20);
books(tea, 0.12, 0.585, -0.08, 3, -0.3);
candlestick(tea, 0.0, 0.585, -0.18, 0.7);
// لمبة أرضية (Torchère)
const torch = group(4.5, 0, -4.55);
lathe([[0.001, 0], [0.16, 0], [0.16, 0.03], [0.05, 0.08], [0.03, 0.3], [0.045, 0.6], [0.025, 0.9], [0.04, 1.2], [0.02, 1.5], [0.001, 1.5]], gold, 0, 0, 0, torch);
const tShade = new THREE.Mesh(new THREE.CylinderGeometry(0.17, 0.25, 0.3, 28, 1, true), glow(0xffc888, 1));
tShade.position.y = 1.65; torch.add(tShade);
sph(0.04, glow(0xffe0a8, 2), 0, 1.6, 0, torch);
plight(0, 1.6, 0, 9, torch);
/* =====================================================
   مكتب الكتابة ✒️
===================================================== */
const dk = group(3.6, 0, 0.5, 0, rightG);
[[-0.68, -0.28], [0.68, -0.28], [-0.68, 0.28], [0.68, 0.28]].forEach(([x, z]) =>
  lathe([[0.001, 0], [0.025, 0], [0.04, 0.08], [0.03, 0.3], [0.045, 0.5], [0.05, 0.64], [0.045, 0.72], [0.001, 0.72]], woodMat, x, 0, z, dk));
box(1.4, 0.14, 0.62, woodMat, 0, 0.65, 0, dk);
[-0.4, 0, 0.4].forEach(x => { box(0.34, 0.1, 0.02, woodLt, x, 0.65, 0.31, dk); sph(0.018, gold, x, 0.65, 0.33, dk); });
box(1.52, 0.05, 0.76, woodLt, 0, 0.745, 0, dk);
box(1.36, 0.008, 0.6, 0x2f5d46, 0, 0.774, 0, dk);
box(1.38, 0.009, 0.62, gold, 0, 0.7735, 0, dk).scale.set(1, 0.3, 1);
// لمبة مصرفي
const bl = group(-0.5, 0.775, -0.12, 0, dk);
lathe([[0.001, 0], [0.07, 0], [0.07, 0.02], [0.03, 0.05], [0.02, 0.1], [0.001, 0.1]], gold, 0, 0, 0, bl);
cyl(0.012, 0.012, 0.3, gold, 0, 0.2, 0, bl, 8);
const blShade = new THREE.Mesh(new THREE.CylinderGeometry(0.075, 0.075, 0.36, 20, 1, true, 0, Math.PI),
  glow(0x2a9a50, 0.9, 0x1f6b3a));
blShade.rotation.z = Math.PI / 2; blShade.position.y = 0.37; bl.add(blShade);
sph(0.025, glow(0xffe0a8, 2), 0, 0.34, 0, bl);
plight(0, 0.33, 0.1, 5, bl, 0xffe0b0);
// حبر وريشة
lathe([[0.001, 0], [0.04, 0], [0.045, 0.04], [0.02, 0.06], [0.025, 0.08], [0.001, 0.08]], mat(0x88aacc, { roughness: 0.1 }), 0.1, 0.775, 0.12, dk);
const quill = cyl(0.004, 0.002, 0.28, 0xf3ead2, 0.12, 0.9, 0.12, dk, 6);
quill.rotation.z = -0.4;
sph(0.02, 0xf3ead2, 0.17, 1.02, 0.12, dk, 0.3, 2.5, 0.8).rotation.z = -0.4;
// كرة أرضية
const gl = group(0.5, 0.775, 0.05, 0, dk);
lathe([[0.001, 0], [0.08, 0], [0.08, 0.015], [0.03, 0.04], [0.02, 0.15], [0.001, 0.15]], gold, 0, 0, 0, gl);
const gMesh = sph(0.15, new THREE.MeshStandardMaterial({ map: globeTex(), roughness: 0.6 }), 0, 0.3, 0, gl);
gMesh.rotation.z = 0.4;
const gRing = new THREE.Mesh(new THREE.TorusGeometry(0.17, 0.008, 8, 40), gold);
gRing.position.y = 0.3; gRing.rotation.y = Math.PI / 2; gRing.rotation.z = 0.4; gl.add(gRing);
books(dk, -0.1, 0.775, -0.2, 4, 0.2);
rbox(0.2, 0.01, 0.28, 0.004, 0xf3ead2, 0.15, 0.78, 0.0, dk).rotation.y = 0.3;
candlestick(dk, 0.62, 0.775, -0.2, 0.8);
// كرسي المكتب
const dch = group(0, 0, 0.95, Math.PI + 0.3, dk);
[[-0.2, -0.2], [0.2, -0.2], [-0.2, 0.2], [0.2, 0.2]].forEach(([x, z]) =>
  lathe([[0.001, 0], [0.02, 0], [0.032, 0.08], [0.022, 0.25], [0.03, 0.44], [0.001, 0.44]], woodMat, x, 0, z, dch));
rbox(0.5, 0.07, 0.48, 0.03, velvetA, 0, 0.47, 0, dch);
[-0.2, 0.2].forEach(x => box(0.04, 0.6, 0.04, woodMat, x, 0.78, -0.2, dch));
box(0.44, 0.06, 0.04, woodMat, 0, 1.1, -0.2, dch);
rbox(0.32, 0.4, 0.03, 0.02, woodLt, 0, 0.82, -0.2, dch);
rbox(0.36, 0.26, 0.05, 0.03, velvetA, 0, 0.9, -0.17, dch);
// لوحة فوق المكتب
artFrame(rightG, 3.6, 2.25, 0.55, 0.75, 2);
/* =====================================================
   اللوحات والإضاءة الجدارية والنباتات
===================================================== */
artFrame(backG, 0, 3.0, 0.95, 0.6, 0);
artFrame(backG, -3.5, 2.2, 0.6, 0.8, 1);
artFrame(backG, 3.5, 2.2, 0.6, 0.8, 2);
sconce(backG, -2.65, 1.95);
sconce(backG, 2.65, 1.95);
const swayers = [];
function bigPlant(x, z, s = 1) {
  const g = group(x, 0, z);
  g.scale.setScalar(s);
  lathe([[0.001, 0], [0.16, 0], [0.2, 0.05], [0.3, 0.25], [0.26, 0.45], [0.3, 0.5], [0.28, 0.52], [0.001, 0.52]], bluePorc, 0, 0, 0, g);
  cyl(0.26, 0.26, 0.03, 0x3a2a20, 0, 0.5, 0, g, 24);
  for (let i = 0; i < 16; i++) {
    const piv = new THREE.Group();
    piv.position.y = 0.5;
    piv.rotation.y = i * 2.4;
    const base = 0.12 + (i % 5) * 0.11;
    piv.rotation.z = base;
    const len = 0.8 + (i % 4) * 0.25;
    cyl(0.01, 0.015, len, 0x4a7a3f, 0, len / 2, 0, piv, 6);
    sph(0.16, [0x3f7a3a, 0x4f8a45, 0x356b32][i % 3], 0, len, 0, piv, 1, 2, 0.2);
    g.add(piv);
    swayers.push({ piv, base, ph: i });
  }
}
bigPlant(-4.2, -4.3, 1.3);
bigPlant(4.2, 4.3, 1.0);
/* =====================================================
   النجفة الكريستال
===================================================== */
const chand = group(0, H, -1.3);
cyl(0.015, 0.015, 0.9, gold, 0, -0.45, 0, chand, 8);
cyl(0.1, 0.1, 0.04, gold, 0, -0.02, 0, chand);
lathe([[0.001, 0], [0.06, 0], [0.12, 0.08], [0.07, 0.16], [0.05, 0.24], [0.12, 0.32], [0.06, 0.4], [0.001, 0.4]], gold, 0, -1.3, 0, chand);
for (let i = 0; i < 6; i++) {
  const arm6 = group(0, 0, 0, i * Math.PI / 3, chand);
  tube([[0.03, -1.12, 0], [0.25, -1.25, 0], [0.45, -1.15, 0], [0.5, -0.98, 0]], 0.014, gold, arm6);
  cyl(0.035, 0.025, 0.04, gold, 0.5, -0.96, 0, arm6, 12);
  cyl(0.015, 0.015, 0.14, cream, 0.5, -0.87, 0, arm6, 10);
  sph(0.012, flameMat, 0.5, -0.77, 0, arm6, 1, 2, 1);
}
const cRing = new THREE.Mesh(new THREE.TorusGeometry(0.36, 0.008, 6, 36), gold);
cRing.position.y = -1.18; cRing.rotation.x = Math.PI / 2; chand.add(cRing);
const crystalMat = new THREE.MeshStandardMaterial({
  color: 0xeaf6ff, transparent: true, opacity: 0.75, roughness: 0.05, metalness: 0.1,
  emissive: 0x9fc8ff, emissiveIntensity: 0.15
});
for (let i = 0; i < 18; i++) {
  const a = i * Math.PI * 2 / 18;
  const cr = new THREE.Mesh(new THREE.OctahedronGeometry(0.035), crystalMat);
  cr.position.set(Math.cos(a) * 0.36, -1.28 - (i % 2) * 0.05, Math.sin(a) * 0.36);
  cr.scale.set(1, 2.2, 1);
  chand.add(cr);
}
cone(0.05, 0.2, crystalMat, 0, -1.5, 0, chand, 8).rotation.x = Math.PI;
plight(0, -1.0, 0, 16, chand, 0xffe2b8);
// وردة السقف
lathe([[0.001, 0], [0.5, 0], [0.52, -0.02], [0.4, -0.04], [0.25, -0.06], [0.1, -0.07], [0.001, -0.07]], trimMat, 0, H, -1.3);
/* =====================================================
   القطة 🐱
===================================================== */
const cat = group(2.0, 0.03, -1.3, 0.6);
const catCol = 0xd9a066, catDark = 0xa9702f;
const catBody = sph(0.16, catCol, 0, 0.1, 0, cat, 1.5, 0.8, 1);
sph(0.1, catCol, 0.25, 0.13, 0.03, cat);
addM(new THREE.ConeGeometry(0.03, 0.06, 4), mat(catCol), 0.26, 0.23, 0.08, cat);
addM(new THREE.ConeGeometry(0.03, 0.06, 4), mat(catCol), 0.26, 0.23, -0.02, cat);
sph(0.012, 0x222222, 0.34, 0.15, 0.07, cat);
sph(0.012, 0x222222, 0.34, 0.15, -0.01, cat);
sph(0.016, 0xe89aa8, 0.355, 0.12, 0.03, cat);
sph(0.05, catDark, -0.05, 0.17, 0.04, cat, 1.6, 0.4, 1.2);
sph(0.04, catDark, 0.08, 0.17, -0.06, cat, 1.4, 0.4, 1);
addM(new THREE.TorusGeometry(0.2, 0.025, 8, 20, Math.PI * 1.1), mat(catCol), 0, 0.03, 0, cat).rotation.x = Math.PI / 2;
/* =====================================================
   ذرات الغبار
===================================================== */
const dustN = 80, dpos = new Float32Array(dustN * 3);
for (let i = 0; i < dustN; i++) {
  dpos[i * 3] = -3 + Math.random() * 7.5;
  dpos[i * 3 + 1] = 0.3 + Math.random() * 2.7;
  dpos[i * 3 + 2] = -4 + Math.random() * 4.5;
}
const dustGeo = new THREE.BufferGeometry();
dustGeo.setAttribute("position", new THREE.BufferAttribute(dpos, 3));
const dust = new THREE.Points(dustGeo, new THREE.PointsMaterial({
  color: 0xfff3cf, size: 0.03, transparent: true, opacity: 0.7, depthWrite: false
}));
scene.add(dust);
/* =====================================================
   الحالة: ليل/نهار - أنوار - مدفأة
===================================================== */
let night = false, lightsOn = true, fireOn = true;
function applyState() {
  hemi.intensity = night ? 0.5 : 1.8;
  hemi.color.set(night ? 0x6f86c8 : 0xffffff);
  hemi.groundColor.set(night ? 0x1a1a2e : 0xd8c8b0);
  sun.intensity = night ? 0.5 : 2.6;
  sun.color.set(night ? 0x8fa8ff : 0xfff0d0);
  scene.background.set(night ? 0x0a1024 : 0xcfdde8);
  skyMat.map = night ? skyNight : skyDay;
  skyMat.needsUpdate = true;
  mirrorMat.emissiveIntensity = night ? 0.05 : 0.3;
  lampLights.forEach(l => l.intensity = lightsOn ? l.userData.k * (night ? 1 : 0.45) : 0);
  glows.forEach(g => g.m.emissiveIntensity = lightsOn ? g.k * (night ? 1.3 : 0.45) : 0);
  fireG.visible = fireOn;
  emberMat.emissiveIntensity = fireOn ? 1.3 : 0;
  dust.visible = !night;
  $("btnTheme").textContent = night ? "☀️ نهار" : "🌙 ليل";
  $("btnLight").textContent = "💡 الأنوار: " + (lightsOn ? "تشغيل" : "إطفاء");
  $("btnFire").textContent = "🔥 المدفأة: " + (fireOn ? "تشغيل" : "إطفاء");
}
$("btnTheme").onclick = () => { night = !night; applyState(); };
$("btnLight").onclick = () => { lightsOn = !lightsOn; applyState(); };
$("btnFire").onclick  = () => { fireOn = !fireOn; applyState(); };
applyState();
/* =====================================================
   لوحة التخصيص 🎨
===================================================== */
const panel = $("panel");
if (innerWidth < 800) panel.classList.add("hide");
$("btnPanel").onclick = () => panel.classList.toggle("hide");
const wallColors = [
  [0xe3d6b4, "كريمي ذهبي"], [0xb5c3a6, "أخضر فاتح"], [0x8fa9c4, "أزرق هادئ"],
  [0xd9a9a6, "وردي قديم"], [0xc4b5d6, "لافندر"], [0x9b2f3e, "عنابي ملكي"],
  [0x2f4b7c, "كحلي ملكي"], [0x3d6149, "أخضر ملكي"], [0xc9a24d, "ذهبي"], [0xd0d0d0, "رمادي فضي"]
];
const woodColors = [
  [0x5b3825, "ماهوجني"], [0x3b2a20, "جوز غامق"], [0x9b6b3f, "بلوط"],
  [0x1f1b1a, "إيبوني"], [0xe9e2d4, "أبيض عاجي"]
];
const bedColors = [
  [0x2f4b7c, "كحلي"], [0x7a2230, "عنابي"], [0x3d6149, "أخضر"], [0xc9a24d, "ذهبي"],
  [0xe9e2d4, "عاجي"], [0x6a4c93, "بنفسجي"], [0xd9a0a8, "وردي"], [0x2b2b2b, "أسود"]
];
const curColors = [
  [0x7a2230, "عنابي"], [0x2f4b7c, "كحلي"], [0x3d6149, "أخضر"], [0xc9a24d, "ذهبي"],
  [0xe9e2d4, "عاجي"], [0x6a4c93, "بنفسجي"], [0xb5654a, "تيراكوتا"], [0x2f6f7a, "تركواز"]
];
function makeSwatches(id, list, onPick) {
  const host = $(id);
  list.forEach(([hex, name]) => {
    const b = document.createElement("button");
    b.className = "sw";
    b.title = name;
    b.style.background = "#" + hex.toString(16).padStart(6, "0");
    b.onclick = () => {
      [...host.children].forEach(x => x.classList.remove("on"));
      b.classList.add("on");
      onPick(hex);
    };
    host.appendChild(b);
  });
}
let wallTarget = "all";
function setWall(hex) {
  if (wallTarget !== "sides") papers.back.forEach(m => fadeTo(m, hex));
  if (wallTarget !== "back")  papers.side.forEach(m => fadeTo(m, hex));
}
makeSwatches("wallSw", wallColors, setWall);
$("wallCustom").oninput = e => setWall(parseInt(e.target.value.slice(1), 16));
document.querySelectorAll("[data-wt]").forEach(b => b.onclick = () => {
  wallTarget = b.dataset.wt;
  document.querySelectorAll("[data-wt]").forEach(x => x.classList.toggle("on", x === b));
});
function setFloor(key) {
  floorMat.map = floorTex[key];
  floorMat.roughness = key === "marble" ? 0.15 : 0.45;
  floorMat.needsUpdate = true;
  document.querySelectorAll("[data-fl]").forEach(x => x.classList.toggle("on", x.dataset.fl === key));
}
document.querySelectorAll("[data-fl]").forEach(b => b.onclick = () => setFloor(b.dataset.fl));
function setWood(hex) { fadeTo(woodMat, hex); fadeTo(woodDark, hex, 0.65); fadeTo(woodLt, hex, 1.35); }
function setBed(hex)  { fadeTo(bedTop, hex); fadeTo(bedHead, hex); fadeTo(bedSide, hex, 0.82); }
function setCur(hex)  { fadeTo(curA, hex); fadeTo(curB, hex, 0.8); }
makeSwatches("woodSw", woodColors, setWood);
makeSwatches("bedSw", bedColors, setBed);
makeSwatches("curSw", curColors, setCur);
$("btnReset").onclick = () => {
  papers.back.concat(papers.side).forEach(m => fadeTo(m, DEF.wall));
  setWood(DEF.wood); setBed(DEF.bed); setCur(DEF.cur);
  setFloor("mahogany");
  wallTarget = "all";
  document.querySelectorAll("[data-wt]").forEach(x => x.classList.toggle("on", x.dataset.wt === "all"));
  document.querySelectorAll("#panel .sw.on").forEach(x => x.classList.remove("on"));
  $("wallCustom").value = "#e3d6b4";
};
/* =====================================================
   زوايا الكاميرا
===================================================== */
const views = {
  general:   { p: [0, 1.9, 4.7],     t: [0, 1.4, -2.5] },
  bed:       { p: [2.8, 1.7, -0.2],  t: [0, 1.0, -3.8] },
  wardrobe:  { p: [-0.5, 1.6, -0.2], t: [-4.6, 1.3, -2.5] },
  dresser:   { p: [0.5, 1.6, 0.8],   t: [4.8, 1.1, 1.5] },
  corner:    { p: [2.2, 1.5, 0.3],   t: [3.9, 0.8, -3.6] },
  desk:      { p: [1.9, 1.7, 2.2],   t: [4.6, 0.9, 3.6] },
  fireplace: { p: [0.5, 1.6, 0.3],   t: [-4.9, 1.2, 0] },
  cat:       { p: [0.4, 1.2, 0.6],   t: [2.0, 0.1, -1.3] }
};
let goal = null;
document.querySelectorAll("[data-view]").forEach(b => {
  b.onclick = () => {
    const v = views[b.dataset.view];
    goal = { p: new THREE.Vector3(...v.p), t: new THREE.Vector3(...v.t) };
  };
});
controls.addEventListener("start", () => goal = null);
/* =====================================================
   وضع الواقع الافتراضي VR 🥽 (نظارة WebXR)
   - العصا الشمال: مشي        - العصا اليمين: لف 45°
   - الزناد (Trigger): اسحب مع التصويب على الأرض وسيب للانتقال (Teleport)
   - X: الأنوار | Y: ليل/نهار | A: المدفأة | B: الرجوع لمكان البداية
===================================================== */
let inVR = false;
const VR_START = new THREE.Vector3(0, 0, 3.6);
const savedCamPos = new THREE.Vector3();
const raycaster = new THREE.Raycaster();
const tmpM = new THREE.Matrix4();
const vrBtnState = {};
let snapLock = false;

const marker = new THREE.Mesh(
  new THREE.RingGeometry(0.15, 0.2, 32).rotateX(-Math.PI / 2),
  new THREE.MeshBasicMaterial({ color: 0xd6b25e, transparent: true, opacity: 0.9 })
);
marker.visible = false;
scene.add(marker);

function clampRig() {
  rig.position.x = THREE.MathUtils.clamp(rig.position.x, -4.5, 4.5);
  rig.position.z = THREE.MathUtils.clamp(rig.position.z, -4.5, 4.5);
}
function teleportTo(p) {
  const h = camera.getWorldPosition(new THREE.Vector3());
  rig.position.x += p.x - h.x;
  rig.position.z += p.z - h.z;
  clampRig();
}
function turnRig(a) {              // لف حوالين مكان الراس
  const h1 = camera.getWorldPosition(new THREE.Vector3());
  rig.rotation.y += a;
  rig.updateMatrixWorld(true);
  const h2 = camera.getWorldPosition(new THREE.Vector3());
  rig.position.x += h1.x - h2.x;
  rig.position.z += h1.z - h2.z;
}

const ctrlFactory = new XRControllerModelFactory();
const ctrls = [];
for (let i = 0; i < 2; i++) {
  const c = renderer.xr.getController(i);
  c.userData.aim = false;
  const line = new THREE.Line(
    new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(), new THREE.Vector3(0, 0, -1)]),
    new THREE.LineBasicMaterial({ color: 0xd6b25e })
  );
  line.scale.z = 4;
  c.add(line);
  c.addEventListener("selectstart", () => c.userData.aim = true);
  c.addEventListener("selectend", () => {
    c.userData.aim = false;
    if (marker.visible && inVR) teleportTo(marker.position);
    marker.visible = false;
  });
  rig.add(c);
  ctrls.push(c);
  const grip = renderer.xr.getControllerGrip(i);
  grip.add(ctrlFactory.createControllerModel(grip));
  rig.add(grip);
}

renderer.xr.addEventListener("sessionstart", () => {
  inVR = true;
  goal = null;
  controls.enabled = false;
  savedCamPos.copy(camera.position);
  camera.position.set(0, 0, 0);
  rig.rotation.set(0, 0, 0);
  rig.position.copy(VR_START);
  renderer.setPixelRatio(1);                                // أداء أفضل في النظارة
  sun.castShadow = false;                                   // إلغاء الظل لتخفيف الحمل
  lampLights.forEach(l => l.visible = l.userData.k >= 10);  // أنوار أقل
  $("ui").style.display = "none";
  panel.classList.add("hide");
});
renderer.xr.addEventListener("sessionend", () => {
  inVR = false;
  rig.position.set(0, 0, 0);
  rig.rotation.set(0, 0, 0);
  camera.position.copy(savedCamPos);
  controls.enabled = true;
  controls.update();
  sun.castShadow = true;
  lampLights.forEach(l => l.visible = true);
  renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
  renderer.setSize(innerWidth, innerHeight);
  $("ui").style.display = "flex";
});

function updateVR(dt) {
  const session = renderer.xr.getSession();
  if (!session) return;

  // مؤشر الانتقال
  marker.visible = false;
  for (const c of ctrls) {
    if (!c.userData.aim) continue;
    tmpM.identity().extractRotation(c.matrixWorld);
    raycaster.ray.origin.setFromMatrixPosition(c.matrixWorld);
    raycaster.ray.direction.set(0, 0, -1).applyMatrix4(tmpM);
    const hit = raycaster.intersectObject(floor, false)[0];
    if (hit) { marker.position.copy(hit.point); marker.position.y = 0.02; marker.visible = true; }
  }

  const dir = camera.getWorldDirection(new THREE.Vector3());
  dir.y = 0; dir.normalize();
  const right = new THREE.Vector3(-dir.z, 0, dir.x);

  for (const src of session.inputSources) {
    const gp = src.gamepad;
    if (!gp) continue;
    const ax = gp.axes.length >= 4 ? [gp.axes[2], gp.axes[3]] : [gp.axes[0], gp.axes[1]];
    const hand = src.handedness;

    if (hand === "left") {
      const x = Math.abs(ax[0]) > 0.15 ? ax[0] : 0;
      const y = Math.abs(ax[1]) > 0.15 ? ax[1] : 0;
      rig.position.addScaledVector(dir, -y * 1.6 * dt);
      rig.position.addScaledVector(right, x * 1.6 * dt);
      clampRig();
    }
    if (hand === "right") {
      if (Math.abs(ax[0]) > 0.7) {
        if (!snapLock) { turnRig(ax[0] > 0 ? -Math.PI / 4 : Math.PI / 4); snapLock = true; }
      } else snapLock = false;
    }

    // الأزرار (ضغطة واحدة)
    const pressed = i => gp.buttons[i] && gp.buttons[i].pressed;
    [4, 5].forEach(i => {
      const key = hand + i;
      const now = !!pressed(i);
      if (now && !vrBtnState[key]) {
        if (hand === "left"  && i === 4) { lightsOn = !lightsOn; applyState(); }
        if (hand === "left"  && i === 5) { night = !night; applyState(); }
        if (hand === "right" && i === 4) { fireOn = !fireOn; applyState(); }
        if (hand === "right" && i === 5) { rig.position.copy(VR_START); rig.rotation.set(0, 0, 0); }
      }
      vrBtnState[key] = now;
    });
  }
}
/* =====================================================
   VR للموبايل (Cardboard) 📱
   شاشة مقسومة نصين + جيروسكوب (بدون مكتبات خارجية)
===================================================== */
class GyroControls {
  constructor(cam) {
    this.cam = cam;
    this.dev = null;
    this.alpha0 = null;
    this.screenAngle = 0;
    this.euler = new THREE.Euler();
    this.q1 = new THREE.Quaternion(-Math.sqrt(0.5), 0, 0, Math.sqrt(0.5));
    this.q0 = new THREE.Quaternion();
    this.zee = new THREE.Vector3(0, 0, 1);
    this.onDev = e => {
      if (e.alpha === null || e.alpha === undefined) return;
      if (this.alpha0 === null) this.alpha0 = e.alpha;   // أول قراءة = الاتجاه الأمامي
      this.dev = e;
    };
    this.onScr = () => {
      this.screenAngle = (screen.orientation && screen.orientation.angle) || window.orientation || 0;
    };
    this.onScr();
    addEventListener("deviceorientation", this.onDev);
    addEventListener("orientationchange", this.onScr);
  }
  recenter() { if (this.dev) this.alpha0 = this.dev.alpha; }
  update() {
    const d = this.dev;
    if (!d) return;
    const r = THREE.MathUtils.degToRad;
    const alpha = r(d.alpha - this.alpha0);
    const beta = r(d.beta || 0);
    const gamma = r(d.gamma || 0);
    const orient = r(this.screenAngle);
    this.euler.set(beta, alpha, -gamma, "YXZ");
    this.cam.quaternion.setFromEuler(this.euler);
    this.cam.quaternion.multiply(this.q1);
    this.cam.quaternion.multiply(this.q0.setFromAxisAngle(this.zee, -orient));
  }
  dispose() {
    removeEventListener("deviceorientation", this.onDev);
    removeEventListener("orientationchange", this.onScr);
  }
}

let cardboard = false, gyro = null;
const stereo = new StereoEffect(renderer);
const exitBtn = document.createElement("button");
exitBtn.textContent = "✖ خروج";
exitBtn.style.cssText = "position:fixed;top:10px;left:50%;transform:translateX(-50%);z-index:20;display:none;padding:8px 16px;border:none;border-radius:9px;background:rgba(0,0,0,.6);color:#fff;font:14px Tahoma";
document.body.appendChild(exitBtn);

async function toggleCardboard() {
  if (!cardboard) {
    // إذن الحركة (iPhone)
    if (typeof DeviceOrientationEvent !== "undefined" && typeof DeviceOrientationEvent.requestPermission === "function") {
      try {
        const r = await DeviceOrientationEvent.requestPermission();
        if (r !== "granted") return;
      } catch (e) { alert("لازم تسمح بإذن حساسات الحركة"); return; }
    }
    cardboard = true;
    goal = null;
    controls.enabled = false;
    camera.position.set(0, 1.6, 3.6);
    gyro = new GyroControls(camera);
    $("ui").style.display = "none";
    panel.classList.add("hide");
    $("hint").style.display = "none";
    exitBtn.style.display = "block";
    const el = document.documentElement;
    if (el.requestFullscreen) { try { await el.requestFullscreen(); } catch (e) {} }
    if (screen.orientation && screen.orientation.lock) { try { await screen.orientation.lock("landscape"); } catch (e) {} }
    stereo.setSize(innerWidth, innerHeight);
  } else {
    cardboard = false;
    if (gyro) gyro.dispose();
    gyro = null;
    camera.quaternion.set(0, 0, 0, 1);
    camera.position.set(0, 1.9, 4.7);
    controls.target.set(0, 1.4, -2.5);
    controls.enabled = true;
    controls.update();
    $("ui").style.display = "flex";
    $("hint").style.display = "block";
    exitBtn.style.display = "none";
    if (document.fullscreenElement && document.exitFullscreen) { try { await document.exitFullscreen(); } catch (e) {} }
    if (screen.orientation && screen.orientation.unlock) { try { screen.orientation.unlock(); } catch (e) {} }
    renderer.setScissorTest(false);
    renderer.setViewport(0, 0, innerWidth, innerHeight);
    renderer.setSize(innerWidth, innerHeight);
  }
}
$("btnCardboard").onclick = toggleCardboard;
exitBtn.onclick = toggleCardboard;
// لمس الشاشة مرتين = إعادة توسيط الاتجاه
let lastTap = 0;
renderer.domElement.addEventListener("touchend", () => {
  if (!cardboard) return;
  const n = Date.now();
  if (n - lastTap < 350 && gyro) gyro.recenter();
  lastTap = n;
});
/* =====================================================
   تشخيص الـ VR
===================================================== */
const hintEl = $("hint");
function hintWarn(txt) { hintEl.textContent = txt; hintEl.style.background = "rgba(170,50,50,.9)"; }
if (!window.isSecureContext) {
  hintWarn("⚠️ الصفحة مش HTTPS — الـ VR مش هيشتغل. ارفعها على Netlify أو GitHub Pages");
} else if (!navigator.xr) {
  hintWarn("ℹ️ المتصفح ده مش بيدعم WebXR — استخدم زر 📱 VR موبايل");
} else {
  navigator.xr.isSessionSupported("immersive-vr").then(ok => {
    if (ok) hintEl.textContent = "✅ الـ VR متاح — اضغط Enter VR تحت";
    else hintWarn("ℹ️ مفيش نظارة VR متصلة — على الموبايل استخدم زر 📱 VR موبايل");
  }).catch(() => {});
}
/* =====================================================
   تغيير الحجم
===================================================== */
addEventListener("resize", () => {
  if (renderer.xr.isPresenting) return;
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  if (cardboard) stereo.setSize(innerWidth, innerHeight);
  else renderer.setSize(innerWidth, innerHeight);
});
/* =====================================================
   التشغيل
===================================================== */
const clock = new THREE.Clock();
let lastT = 0;
function animate() {
  const t = clock.getElapsedTime();
  const dt = Math.min(t - lastT, 0.1);
  lastT = t;
  if (inVR) {
    updateVR(dt);
  } else if (cardboard) {
    if (gyro) gyro.update();
  } else {
    if (goal) {
      camera.position.lerp(goal.p, 0.06);
      controls.target.lerp(goal.t, 0.06);
      if (camera.position.distanceTo(goal.p) < 0.02) goal = null;
    }
    controls.update();
  }
  // انتقال الألوان بنعومة
  fades.forEach(f => f.m.color.lerp(f.c, 0.12));
  // الساعة الجدّية
  const d = new Date();
  const s = d.getSeconds() + d.getMilliseconds() / 1000;
  const m = d.getMinutes() + s / 60;
  const h = (d.getHours() % 12) + m / 60;
  hSec.rotation.z = -s / 60 * Math.PI * 2;
  hMin.rotation.z = -m / 60 * Math.PI * 2;
  hHour.rotation.z = -h / 12 * Math.PI * 2;
  pend.rotation.z = Math.sin(t * Math.PI) * 0.12;
  // النار
  if (fireOn) {
    flames.forEach(f => {
      const k = 0.8 + Math.sin(t * 9 + f.ph) * 0.22 + Math.sin(t * 15 + f.ph * 2) * 0.1;
      f.m.scale.set(1 - (k - 1) * 0.3, k, 1 - (k - 1) * 0.3);
      f.m.position.y = f.y0 + (k - 1) * f.h / 2;
      f.m.rotation.z = Math.sin(t * 6 + f.ph) * 0.08;
    });
    fireLight.intensity = (night ? 9 : 5) + Math.sin(t * 13) * 1.2 + Math.sin(t * 7.3) * 0.8;
  } else {
    fireLight.intensity = 0;
  }
  // النباتات والقطة
  swayers.forEach(o => o.piv.rotation.z = o.base + Math.sin(t * 1.2 + o.ph) * 0.03);
  catBody.scale.y = 0.8 + Math.sin(t * 2) * 0.03;
  // الغبار
  if (dust.visible) {
    for (let i = 0; i < dustN; i++) {
      dpos[i * 3] += Math.sin(t + i) * 0.0004;
      dpos[i * 3 + 1] += 0.0006;
      if (dpos[i * 3 + 1] > 3) dpos[i * 3 + 1] = 0.3;
    }
    dustGeo.attributes.position.needsUpdate = true;
  }
  if (cardboard && !renderer.xr.isPresenting) stereo.render(scene, camera);
  else renderer.render(scene, camera);
}
renderer.setAnimationLoop(animate);
</script>
</body>
</html>
