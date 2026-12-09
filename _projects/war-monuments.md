---
layout: project
theme: monuments
order: 4
title: War Monuments in the Islamic World
slug_label: Project 4
eyebrow: MUD Foundation · CIM 423 × Art History · University of Miami
thumb: /assets/images/monuments/hall.jpg
thumb_pos: 50% 50%
tagline: A walk-through museum hall of 12 wars, each with what was lost on one wall and what was made after on the other.
meta: MUD Foundation · Blender · JavaScript
font_url: https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Source+Sans+3:wght@400;600;700&display=swap
links:
  - label: Enter the hall
    url: https://verse.mud.foundation/eKi2XUQ
    primary: true
  - label: Back to the class portal
    url: https://verse.mud.foundation/fxCYMG6
sections:
  - {id: watch, label: Watch}
  - {id: summary, label: Summary}
  - {id: bays, label: The 12 Bays}
  - {id: features, label: Features}
  - {id: build, label: How It Was Built}
  - {id: design, label: Design}
  - {id: media, label: Media}
  - {id: code, label: Code}
  - {id: credits, label: Credits}
scripts:
  - /assets/js/music.js
---

<div class="tile-band" aria-hidden="true"></div>

<h2 id="watch" class="reveal">Watch the walkthrough</h2>

<figure class="video-card reveal">
<video controls preload="metadata" playsinline poster="{{ site.baseurl }}/assets/images/monuments/walkthrough-poster.jpg" aria-label="War Monuments in the Islamic World walkthrough, about 2 minutes">
<source src="{{ site.baseurl }}/assets/videos/war-monuments-walkthrough.mp4" type="video/mp4">
</video>
<figcaption>Walkthrough (2:01, sound on): the entrance sign, all 12 bays, two signs opened full screen, and the four sound buttons.</figcaption>
</figure>

<h2 id="summary" class="reveal">Summary</h2>

<p class="lead reveal"><b>War Monuments in the Islamic World</b> is a virtual museum hall built in MUD Foundation for an art history class, made with my partner <b>Eli Parsi</b>. The hall runs through 12 wars in order, from the conquest of Mecca in 630 to the fight against ISIS in Mosul. Every bay asks the same question: when a war destroys a monument, what gets made in its place? The <b>left wall (blue)</b> shows what was lost. The <b>right wall (gold)</b> shows what was built, painted or rebuilt after. <a href="https://verse.mud.foundation/eKi2XUQ" target="_blank" rel="noopener">Enter the hall</a>.</p>

<div class="stat-row reveal">
  <div><b>12</b><span>wars, 630 to 2025</span></div>
  <div><b>24</b><span>objects and signs</span></div>
  <div><b>4</b><span>sound stations</span></div>
  <div><b>78 m</b><span>of hall</span></div>
</div>

<h2 id="bays" class="reveal">The 12 Bays</h2>

<p class="reveal">Walk straight down the carpet. Each bay is one war, and each sign is clickable.</p>
<p class="legend reveal"><span><i style="background:var(--lost)"></i>Lost (left wall)</span><span><i style="background:var(--gained)"></i>Gained (right wall)</span><span style="color:var(--cyan)">&#9835; Sound station</span></p>

<div class="bay-table reveal" role="table">
  <div class="bt-row bt-head" role="row"><span>Bay</span><span>War</span><span class="lh">Lost</span><span class="gh">Gained</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>1</b>630</span><span class="bt-war">Conquest of Mecca</span><span class="bt-l">Idols and paintings of the Kaaba</span><span class="bt-g">The emptied Kaaba</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>2</b>630s to 710s</span><span class="bt-war">Arab Conquest of Iran</span><span class="bt-l">The Persian kings (Shahnama of Rostam)</span><span class="bt-g">The Six Kings fresco, Qusayr Amra</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>3</b>680</span><span class="bt-war">Karbala<em class="snd">&#9835; Tea pour</em></span><span class="bt-l">Shrine of Imam Husayn</span><span class="bt-g">Coffeehouse painting of Karbala</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>4</b>1099 to 1187</span><span class="bt-war">The Crusades</span><span class="bt-l">Nur al-Din's minbar (burned 1969)</span><span class="bt-g">The 2007 replica minbar</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>5</b>1258</span><span class="bt-war">Mongol Sack of Baghdad</span><span class="bt-l">The libraries of Baghdad (an empty plinth)</span><span class="bt-g">The Great Mongol Shahnama</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>6</b>1370s to 1405</span><span class="bt-war">Timur's Campaigns</span><span class="bt-l">Umayyad Mosque, Damascus</span><span class="bt-g">Bibi-Khanym Mosque, Samarkand</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>7</b>1453</span><span class="bt-war">Fall of Constantinople<em class="snd">&#9835; Byzantine chant to adhan</em></span><span class="bt-l">The Deesis mosaic</span><span class="bt-g">Hagia Sophia as a mosque</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>8</b>1514</span><span class="bt-war">Battle of Chaldiran</span><span class="bt-l">The Safavid army</span><span class="bt-g">The Chaldiran mural, Isfahan</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>9</b>1975 to 1990</span><span class="bt-war">Lebanese Civil War<em class="snd">&#9835; Shelling in Beirut</em></span><span class="bt-l">The Martyrs' Statue, undamaged</span><span class="bt-g">The statue with its bullet holes kept</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>10</b>2001</span><span class="bt-war">Afghanistan<em class="snd">&#9835; Dynamite at Bamiyan</em></span><span class="bt-l">The Bamiyan Buddhas</span><span class="bt-g">The empty niche</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>11</b>2011 onward</span><span class="bt-war">Syria</span><span class="bt-l">Minaret of the Great Mosque of Aleppo</span><span class="bt-g">"Monument" by Manaf Halbouni</span></div>
  <div class="bt-row" role="row"><span class="bt-n"><b>12</b>2014 to 2017</span><span class="bt-war">Iraq and ISIS</span><span class="bt-l">The al-Hadba minaret</span><span class="bt-g">The rebuilt al-Hadba, 2025</span></div>
</div>

<h2 id="features" class="reveal">Features</h2>

<div class="act-grid">
  <div class="act reveal"><span class="ic">Read</span><h3>Click to read full screen</h3><p>Hover a sign and it grows a little. Click it and the sign opens big and centered on your screen with the room dimmed, so nobody walking past can block it. Click anywhere to close.</p></div>
  <div class="act reveal"><span class="ic">Listen</span><h3>Sound stations</h3><p>Four bays have a play button above the sign. It glows gold on hover, turns into a green pause button while playing, and the label switches to "Playing, click to pause." Only one sound plays at a time.</p></div>
  <div class="act reveal"><span class="ic">Compare</span><h3>Lost vs. gained</h3><p>Lost objects that no longer exist are shown as translucent blue "ghosts." What replaced them stands solid on the other wall.</p></div>
  <div class="act reveal"><span class="ic">Orient</span><h3>Entrance sign</h3><p>One sign at the door explains the whole idea: walk forward, blue is lost, gold is gained, and click any sign to read it.</p></div>
</div>

<h2 id="build" class="reveal">How It Was Built</h2>

<ol class="reveal">
<li><b>Blueprint.</b> Eli researched the 12 wars, picked the lost and gained pair for each bay, and wrote the sound ideas. That plan set the order of the whole hall.</li>
<li><b>The hall in Blender, from code.</b> The building is generated by a Python script: arches, columns, carpet, tile band, plinths and sign stands for all 12 bays. Changing the layout means editing numbers and rerunning, not moving objects by hand.</li>
<li><b>3D models.</b> Eli supplied the Kaaba, the Bamiyan Buddha and both Nur al-Din minbars. Seven more (al-Hadba, the Aleppo minaret, the Martyrs' Statue, the three buses, the Umayyad Mosque, Bibi-Khanym and Hagia Sophia) were generated with Meshy from photos, then cut down to about 26,000 triangles each, textured with brick, tile, patina and plaster, and colored by height.</li>
<li><b>The blue ghosts.</b> The translucent effect is a material set in the Blender Python script. It uses a pale blue color, 38% opacity so you can see through it, a soft blue glow (emission) so it still reads in the hall, and alpha blending. For the Martyrs' Statue and al-Hadba, the ghost and the solid version are the same model with different materials. The original Nur al-Din minbar is the exception: it keeps its own texture and is only turned down to 40% opacity.</li>
<li><b>Signs.</b> All 25 signs are rendered as images from one text file, so the wording stays consistent and one edit fixes every copy.</li>
<li><b>Shrinking for the web.</b> MUD rejects big files, so a Node script resizes textures, rebuilds smooth shading and splits the exhibits into five parts under 3.6 MB each.</li>
<li><b>Interaction in MUD.</b> The popups and sound buttons are one Behaviour script (below). MUD's built-in image popup and audio icon did not work the way we needed, so the script draws its own.</li>
</ol>

<h2 id="design" class="reveal">Design Choices</h2>

<div class="design-grid reveal">
  <div><h3>Spatial design</h3><ul>
    <li>One straight hall in time order, so walking forward is moving forward in history.</li>
    <li>Lost always on the left, gained always on the right, in every bay.</li>
    <li>Photos sit above and behind their 3D models so the model never hides them.</li>
  </ul></div>
  <div><h3>Interaction</h3><ul>
    <li>Everything you can click reacts on hover, so you know it is clickable before you click.</li>
    <li>Sounds are opt in. Nothing plays until you press play, so the hall stays quiet.</li>
    <li>The reading popup locks to your screen, so other visitors cannot block it.</li>
  </ul></div>
  <div><h3>Visual language</h3><ul>
    <li>Blue for loss and gold for what came after, on signs, walls and the entrance legend.</li>
    <li>Translucent blue ghosts for monuments that no longer exist.</li>
    <li>Arches, striped voussoirs and a tile band borrowed from mosque architecture.</li>
  </ul></div>
  <div><h3>Limits</h3><ul>
    <li>The popups and sound buttons use the mouse, so they are built for a computer browser, not a headset.</li>
    <li>The Meshy models are simplified stand-ins. Real scans can replace them later without moving anything else.</li>
    <li>Class projects can only publish to MUD's development link.</li>
  </ul></div>
</div>

<h2 id="media" class="reveal">Media</h2>

<p class="reveal">Click any image to enlarge it.</p>

<div class="gallery reveal">
<figure><img src="{{ site.baseurl }}/assets/images/monuments/entrance.jpg" alt="The entrance: the how-to sign and the start of the carpet." loading="lazy"><figcaption>The entrance: the how-to sign and the start of the carpet.</figcaption></figure>
<figure><img src="{{ site.baseurl }}/assets/images/monuments/hall.jpg" alt="Looking down the hall: blue lost signs on the left, gold gained signs on the right." loading="lazy"><figcaption>Looking down the hall: blue lost signs on the left, gold gained signs on the right.</figcaption></figure>
<figure><img src="{{ site.baseurl }}/assets/images/monuments/popup.jpg" alt="Clicking a sign opens it full screen with the room dimmed." loading="lazy"><figcaption>Clicking a sign opens it full screen with the room dimmed.</figcaption></figure>
<figure><img src="{{ site.baseurl }}/assets/images/monuments/sound.jpg" alt="A sound station playing: green pause button and pulsing ring." loading="lazy"><figcaption>A sound station playing: green pause button and pulsing ring.</figcaption></figure>
<figure><img src="{{ site.baseurl }}/assets/images/monuments/timur.jpg" alt="Bay 6, Timur: Bibi-Khanym Mosque with its photo raised above the model." loading="lazy"><figcaption>Bay 6, Timur: Bibi-Khanym Mosque with its photo raised above the model.</figcaption></figure>
<figure><img src="{{ site.baseurl }}/assets/images/monuments/beirut.jpg" alt="Bay 9, Beirut: the Martyrs' Statue as a ghost on the lost wall." loading="lazy"><figcaption>Bay 9, Beirut: the Martyrs' Statue as a ghost on the lost wall.</figcaption></figure>
<figure><img src="{{ site.baseurl }}/assets/images/monuments/bamiyan.jpg" alt="Bay 10, Bamiyan: the Buddhas and the dynamite sound station." loading="lazy"><figcaption>Bay 10, Bamiyan: the Buddhas and the dynamite sound station.</figcaption></figure>
<figure><img src="{{ site.baseurl }}/assets/images/monuments/mosul.jpg" alt="Bay 12, Mosul: the rebuilt al-Hadba minaret, lean kept on purpose." loading="lazy"><figcaption>Bay 12, Mosul: the rebuilt al-Hadba minaret, lean kept on purpose.</figcaption></figure>
</div>

<h2 id="code" class="reveal">Code</h2>

<p class="reveal">All the interaction is one Behaviour script inside the MUD XR Creator. These three pieces are the heart of it (trimmed for readability).</p>

<div class="snip reveal"><h3>1. Find what the mouse is over</h3><p>Every frame, cast a ray from the mouse into the scene and check the sound buttons and signs. Whatever it hits gets the hover effect.</p><pre><code>function pick() {
  const r = Input.mouse.raycast(camera);
  const targets = [];
  for (const b of buttons) { targets.push(b.disc); targets.push(b.label); }
  for (const c of cards) targets.push(c);
  const hits = r.raycaster.intersectObjects(targets, false);
  if (!hits.length || hits[0].distance &gt; 7) return null;   // ignore far-away signs
  const o = hits[0].object;
  if (o.userData.hallBtn) return { kind: 'btn', btn: o.userData.hallBtn };
  if (o.userData.hallCard) return { kind: 'card', mesh: o };
  return null;
}</code></pre></div>

<div class="snip reveal"><h3>2. The full-screen sign</h3><p>The popup is a copy of the sign attached to the camera itself, drawn on top of everything. That is why nobody can walk in front of it.</p><pre><code>function openHud(mesh) {
  const d = 0.6;                                    // meters in front of the eyes
  const img = mesh.material.map.image;
  const aspect = img.width / img.height;
  const vh = 2 * d * Math.tan(camera.fov * M_PI / 360), vw = vh * camera.aspect;
  let h = vh * 0.76, w = h * aspect;                // fit the screen
  const group = new THREE.Group();
  const dim = new THREE.Mesh(new THREE.PlaneGeometry(vw * 3, vh * 3),
    new THREE.MeshBasicMaterial({ color: 0x000000, transparent: true, opacity: 0.72, depthTest: false }));
  const panel = new THREE.Mesh(new THREE.PlaneGeometry(w, h),
    new THREE.MeshBasicMaterial({ map: mesh.material.map, depthTest: false }));
  panel.renderOrder = 9999;                         // always on top
  group.add(dim); group.add(panel);
  camera.add(group);                                // moves with your head
}</code></pre></div>

<div class="snip reveal"><h3>3. Play and pause</h3><p>Each station owns a positional sound. Starting one stops any other, and the button redraws itself as play or pause.</p><pre><code>function toggle(btn) {
  if (btn.playing) {
    btn.audio.pause(); btn.playing = false;
  } else {
    for (const o of buttons) if (o !== btn &amp;&amp; o.playing) { o.audio.stop(); o.playing = false; drawButton(o); }
    btn.audio.play(); btn.playing = true;
  }
  drawButton(btn);   // green pause icon + "Playing, click to pause"
}</code></pre></div>

<h2 id="credits" class="reveal">Credits</h2>

<details class="reveal" open><summary>Team, models, sounds and images</summary>

<p><b>Built with Eli Parsi</b>, who did the research, the 12-bay blueprint, the sound plan, the photos and the Byzantine chant to adhan recording.</p>

<p><b>3D models:</b> Kaaba, Bamiyan Buddha and both Nur al-Din minbars supplied by Eli Parsi. Al-Hadba, Aleppo minaret, Martyrs' Statue, the three buses, Umayyad Mosque, Bibi-Khanym and Hagia Sophia generated with Meshy (free plan, CC BY 4.0).</p>

<p><b>Sounds (Wikimedia Commons):</b> "Pouring iced tea" by chocoholic (public domain). "Sexton artillery firing" by LouiseBrown1981 (CC BY-SA 3.0), mixed with "Gunshots 8" by aradlaw (public domain). "Explosion 10" by tcpp and "Explosion-LS100155" by Fg2 (public domain), layered into one blast.</p>

<p><b>Images:</b> artwork and site photos gathered by Eli Parsi for the class, plus the Chaldiran mural and the Six Kings drawing from Wikimedia Commons. Used for an educational class project.</p>

</details>
