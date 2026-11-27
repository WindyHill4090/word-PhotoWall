# word-PhotoWall
网页版照片墙，支持摄像头识别手势
[word PhotoWall.html](https://github.com/user-attachments/files/35503797/word.PhotoWall.html)
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Particle Earth</title>
  <style>
    :root { color-scheme: dark; }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      overflow: hidden;
      background: radial-gradient(circle at 50% 50%, #102238 0, #07111e 48%, #02050a 100%);
      font-family: Inter, "Microsoft YaHei", sans-serif;
    }
    canvas { display: block; }
    #cameraPreview {
      position: fixed;
      right: 16px;
      bottom: 16px;
      width: 240px;
      height: 180px;
      object-fit: cover;
      border: 1px solid rgba(145, 210, 255, 0.32);
      border-radius: 12px;
      transform: scaleX(-1);
      opacity: 0.72;
      box-shadow: 0 12px 40px rgba(0, 0, 0, 0.35);
      z-index: 4;
    }
    #status {
      position: fixed;
      left: 18px;
      top: 18px;
      min-width: 180px;
      padding: 10px 12px;
      border: 1px solid rgba(145, 210, 255, 0.18);
      border-radius: 10px;
      background: rgba(3, 10, 18, 0.58);
      color: #b8dfff;
      font-size: 13px;
      line-height: 1.7;
      backdrop-filter: blur(12px);
      z-index: 5;
      pointer-events: none;
    }
    #status strong { color: #eff8ff; }
    #gestureHints {
      transition: opacity 0.8s ease, transform 0.8s ease;
    }
    #gestureHints.hidden {
      opacity: 0;
      transform: translateY(-4px);
    }
    #startCamera {
      position: fixed;
      left: 50%;
      bottom: 24px;
      transform: translateX(-50%);
      border: 1px solid rgba(181, 225, 255, 0.46);
      border-radius: 999px;
      padding: 11px 18px;
      background: rgba(8, 22, 38, 0.86);
      color: #edf7ff;
      font: 600 14px "Microsoft YaHei", sans-serif;
      cursor: pointer;
      z-index: 6;
      backdrop-filter: blur(12px);
    }
    #photoFolderInput {
      display: none;
    }
    #addPhotoFolder {
      position: fixed;
      right: 16px;
      top: 16px;
      border: 1px solid rgba(181, 225, 255, 0.46);
      border-radius: 999px;
      padding: 9px 14px;
      background: rgba(8, 22, 38, 0.86);
      color: #edf7ff;
      font: 600 13px "Microsoft YaHei", sans-serif;
      cursor: pointer;
      z-index: 6;
      backdrop-filter: blur(12px);
    }
    #fullscreenButton {
      position: fixed;
      right: 16px;
      top: 58px;
      border: 1px solid rgba(181, 225, 255, 0.46);
      border-radius: 999px;
      padding: 9px 14px;
      background: rgba(8, 22, 38, 0.86);
      color: #edf7ff;
      font: 600 13px "Microsoft YaHei", sans-serif;
      cursor: pointer;
      z-index: 6;
      backdrop-filter: blur(12px);
    }
    #fullscreenButton:disabled,
    #addPhotoFolder:disabled,
    #startCamera:disabled {
      opacity: 0.48;
      cursor: not-allowed;
    }
    #importProgress {
      position: fixed;
      top: 16px;
      left: 50%;
      transform: translateX(-50%);
      width: min(360px, calc(100vw - 32px));
      padding: 12px 16px;
      border: 1px solid rgba(145, 210, 255, 0.24);
      border-radius: 12px;
      background: rgba(3, 10, 18, 0.82);
      color: #e7f5ff;
      font-size: 13px;
      z-index: 8;
      backdrop-filter: blur(12px);
    }
    #importProgress progress {
      display: block;
      width: 100%;
      height: 8px;
      margin-top: 8px;
      accent-color: #6bc8ff;
    }
  </style>
  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js",
        "@mediapipe/tasks-vision": "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.18/+esm"
      }
    }
  </script>
</head>
<body>
  <video id="cameraPreview" autoplay playsinline muted></video>
  <div id="status">状态：<strong id="stateText">等待手势启动</strong><div id="gestureHints">握拳：地球<br>张开手掌左右/上下摆动：切换照片<br>捏住：照片特写；手靠近放大、远离缩小</div></div>
  <button id="startCamera" disabled>启动摄像头手势识别</button>
  <input id="photoFolderInput" type="file" accept="image/*,.heic,.heif,.heics,.heifs" webkitdirectory directory multiple />
  <button id="addPhotoFolder">选择照片文件夹</button>
  <button id="fullscreenButton" disabled>进入全屏</button>
  <div id="importProgress" hidden>
    <span id="importProgressLabel">准备处理照片</span>
    <progress id="importProgressBar" max="100" value="0"></progress>
  </div>

  <script type="module">
    import * as THREE from "three";
    import { HandLandmarker, FilesetResolver } from "@mediapipe/tasks-vision";

    const stateText = document.getElementById("stateText");
    const startButton = document.getElementById("startCamera");
    const cameraPreview = document.getElementById("cameraPreview");
    const gestureHints = document.getElementById("gestureHints");
    const fullscreenButton = document.getElementById("fullscreenButton");
    const importProgress = document.getElementById("importProgress");
    const importProgressBar = document.getElementById("importProgressBar");
    const importProgressLabel = document.getElementById("importProgressLabel");

    setTimeout(() => {
      gestureHints.classList.add("hidden");
      setTimeout(() => gestureHints.hidden = true, 850);
    }, 5000);

    fullscreenButton.addEventListener("click", async () => {
      try {
        await document.documentElement.requestFullscreen();
      } catch (error) {
        console.error("全屏启动失败:", error);
        stateText.textContent = "无法进入全屏";
      }
    });

    document.addEventListener("fullscreenchange", () => {
      fullscreenButton.hidden = Boolean(document.fullscreenElement);
    });

    const scene = new THREE.Scene();
    scene.fog = new THREE.FogExp2(0x02050a, 0.012);

    const camera = new THREE.PerspectiveCamera(42, innerWidth / innerHeight, 0.1, 100);
    camera.position.set(0, 0, 7.5);

    const renderer = new THREE.WebGLRenderer({
      antialias: false,
      alpha: true,
      powerPreference: "high-performance"
    });
    renderer.setPixelRatio(Math.min(devicePixelRatio, 1.25));
    renderer.setSize(innerWidth, innerHeight);
    document.body.prepend(renderer.domElement);

    const particleGroup = new THREE.Group();
    scene.add(particleGroup);

    const count = 12000;
    const radius = 2.15;
    const positions = new Float32Array(count * 3);
    const colors = new Float32Array(count * 3);
    const basePositions = new Float32Array(count * 3);
    const randomOffsets = new Float32Array(count);
    const color = new THREE.Color();

    for (let i = 0; i < count; i++) {
      const y = 1 - (i / (count - 1)) * 2;
      const ringRadius = Math.sqrt(Math.max(0, 1 - y * y));
      const goldenAngle = Math.PI * (3 - Math.sqrt(5));
      const theta = goldenAngle * i;

      let x = Math.cos(theta) * ringRadius;
      let z = Math.sin(theta) * ringRadius;

      // A soft, ocean-blue base with brighter latitude details.
      const latitude = y * 90;
      const longitude = (theta * 180 / Math.PI) % 360;
      const landNoise = Math.sin(longitude * 0.07) * Math.cos(latitude * 0.11)
        + Math.sin((longitude + latitude) * 0.045) * 0.55;
      const land = landNoise > 0.38 ? 1 : 0;

      if (land) {
        color.setHSL(0.10 + Math.random() * 0.07, 0.55, 0.48 + Math.random() * 0.18);
      } else {
        color.setHSL(0.54 + Math.random() * 0.035, 0.72, 0.42 + Math.random() * 0.22);
      }

      const surfaceRadius = radius + (Math.random() - 0.5) * 0.018;
      x *= surfaceRadius;
      z *= surfaceRadius;
      const py = y * surfaceRadius;

      const stride = i * 3;
      positions[stride] = basePositions[stride] = x;
      positions[stride + 1] = basePositions[stride + 1] = py;
      positions[stride + 2] = basePositions[stride + 2] = z;
      colors[stride] = color.r;
      colors[stride + 1] = color.g;
      colors[stride + 2] = color.b;
      randomOffsets[i] = Math.random();
    }

    const geometry = new THREE.BufferGeometry();
    geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));
    geometry.setAttribute("color", new THREE.BufferAttribute(colors, 3));

    const material = new THREE.PointsMaterial({
      size: 0.018,
      sizeAttenuation: true,
      vertexColors: true,
      transparent: true,
      opacity: 0.92,
      depthWrite: false,
      blending: THREE.AdditiveBlending
    });

    const particles = new THREE.Points(geometry, material);
    particleGroup.add(particles);

    const atmosphere = new THREE.Mesh(
      new THREE.SphereGeometry(radius * 1.035, 48, 32),
      new THREE.MeshBasicMaterial({
        color: 0x58adff,
        transparent: true,
        opacity: 0.045,
        side: THREE.BackSide,
        blending: THREE.AdditiveBlending
      })
    );
    particleGroup.add(atmosphere);

    const photoGroup = new THREE.Group();
    scene.add(photoGroup);
    let photoCards = [];
    let activePhoto = 0;
    let previousPhoto = 0;
    let switchDirection = 1;
    let switchDirectionY = 0;
    let switchProgress = 1;
    let photoColumns = 4;
    let photoFiles = [];
    let photoThumbnails = [];
    const photoTextureCache = new Map();
    const photoTextureTasks = new Map();
    let wallMode = false;
    let featureMode = false;
    let wallBlend = 0;
    let wallSelection = 0;
    let targetPhotoTiltX = 0;
    let targetPhotoTiltY = 0;
    let targetPhotoRoll = 0;
    let photoTiltX = 0;
    let photoTiltY = 0;
    let photoRoll = 0;
    let targetFeatureZoom = 1;
    let featureZoom = 1;
    let featureHandSizeBaseline = 0;
    let pinchOrientationBaseline = null;
    let featureStartX = 0;
    let featureStartY = 0;
    let currentPose = "earth";
    let pendingBatchRefresh = false;
    let wallColumns = 8;
    let wallBatch = [];
    let photoGestureTime = 0;
    let pinchToWallCandidateSince = null;
    let wallToEarthCandidateSince = null;
    let lastPalmX = null;
    let lastPalmY = null;
    let palmTravelX = 0;
    let palmTravelY = 0;

    function makePlaceholderTexture(index) {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 320;
      const context = canvas.getContext("2d");
      const gradient = context.createLinearGradient(0, 0, 512, 320);
      gradient.addColorStop(0, index % 2 ? "#123a5a" : "#263b67");
      gradient.addColorStop(1, index % 2 ? "#1b8ca4" : "#8a6ab8");
      context.fillStyle = gradient;
      context.fillRect(0, 0, 512, 320);
      context.fillStyle = "rgba(255,255,255,.9)";
      context.font = "bold 34px Microsoft YaHei";
      context.textAlign = "center";
      context.fillText("照片素材 " + (index + 1), 256, 170);
      return new THREE.CanvasTexture(canvas);
    }

    function clearPhotoCards() {
      for (const card of photoCards) {
        photoGroup.remove(card);
        card.geometry.dispose();
        card.material.map?.dispose();
        card.material.dispose();
      }
      photoCards = [];
    }

    function fitCardToTexture(card, texture) {
      const image = texture.image;
      const width = image?.naturalWidth || image?.width;
      const height = image?.naturalHeight || image?.height;
      if (!width || !height) return;

      const aspect = width / height;
      const maxWidth = card.userData.wallTile ? 1.18 : 2.15;
      const maxHeight = card.userData.wallTile ? 0.74 : 1.34;
      let cardWidth;
      let cardHeight;

      if (aspect >= maxWidth / maxHeight) {
        cardWidth = maxWidth;
        cardHeight = maxWidth / aspect;
      } else {
        cardHeight = maxHeight;
        cardWidth = maxHeight * aspect;
      }

      card.geometry.dispose();
      card.geometry = new THREE.PlaneGeometry(cardWidth, cardHeight);
    }

    function createPhotoCards(textures) {
      clearPhotoCards();
      const sources = textures.length
        ? textures
        : Array.from(
            { length: 12 },
            (_, index) => makePlaceholderTexture(index)
          );

      sources.forEach((texture) => {
        texture.colorSpace = THREE.SRGBColorSpace;
        const geometry = new THREE.PlaneGeometry(2.15, 1.34);
        const material = new THREE.MeshBasicMaterial({
          map: texture,
          transparent: true,
          opacity: 0,
          side: THREE.DoubleSide
        });
        const card = new THREE.Mesh(geometry, material);
        texture.userData.fitCard = () => fitCardToTexture(card, texture);
        if (texture.image) {
          fitCardToTexture(card, texture);
        } else {
          texture.onUpdate = () => texture.userData.fitCard?.();
        }
        photoGroup.add(card);
        photoCards.push(card);
      });
      activePhoto = 0;
      previousPhoto = 0;
    }

    let activeImageDecodes = 0;
    const imageDecodeQueue = [];
    let heic2anyPromise = null;

    function isHeifFile(file) {
      return /\.(heic|heif|heics|heifs)$/i.test(file.name) ||
        /^image\/hei[cf](?:-sequence)?$/i.test(file.type);
    }

    async function getDecodablePhotoSource(file) {
      if (!isHeifFile(file)) return file;

      if (!heic2anyPromise) {
        heic2anyPromise = new Promise((resolve, reject) => {
          const script = document.createElement("script");
          script.src = "https://cdn.jsdelivr.net/npm/heic2any@0.0.4/dist/heic2any.min.js";
          script.async = true;
          script.onload = () => {
            if (typeof window.heic2any === "function") {
              resolve(window.heic2any);
            } else {
              reject(new Error("HEIF解码组件加载后不可用"));
            }
          };
          script.onerror = () => reject(new Error("HEIF解码组件加载失败，请检查网络"));
          document.head.appendChild(script);
        }).catch(error => {
          heic2anyPromise = null;
          throw error;
        });
      }

      const convertHeif = await heic2anyPromise;
      const converted = await convertHeif({
        blob: file,
        toType: "image/jpeg",
        quality: 0.92
      });
      const source = Array.isArray(converted) ? converted[0] : converted;
      if (!(source instanceof Blob)) {
        throw new Error(`HEIF照片转换失败：${file.name}`);
      }
      return source;
    }

    async function withImageDecodeSlot(decode) {
      if (activeImageDecodes >= 4) {
        await new Promise(resolve => imageDecodeQueue.push(resolve));
      } else {
        activeImageDecodes++;
      }

      try {
        return await decode();
      } finally {
        const next = imageDecodeQueue.shift();
        if (next) next();
        else activeImageDecodes--;
      }
    }

    async function getLazyTexture(index, maxEdge = 1400) {
      const cacheKey = `${index}:${maxEdge}`;
      if (photoTextureCache.has(cacheKey)) return photoTextureCache.get(cacheKey);
      if (photoTextureTasks.has(cacheKey)) return photoTextureTasks.get(cacheKey);

      const file = photoFiles[index];
      if (!file) return null;
      const task = withImageDecodeSlot(async () => {
        if (photoTextureCache.has(cacheKey)) return photoTextureCache.get(cacheKey);
        const source = maxEdge <= 256 && photoThumbnails[index]
          ? photoThumbnails[index]
          : await getDecodablePhotoSource(file);
        const bitmap = await createImageBitmap(source);
        try {
          const resize = Math.min(1, maxEdge / Math.max(bitmap.width, bitmap.height));
          const sourceWidth = Math.max(1, Math.round(bitmap.width * resize));
          const sourceHeight = Math.max(1, Math.round(bitmap.height * resize));
          const canvas = document.createElement("canvas");
          canvas.width = sourceWidth;
          canvas.height = sourceHeight;
          canvas.getContext("2d").drawImage(bitmap, 0, 0, sourceWidth, sourceHeight);

          const texture = new THREE.CanvasTexture(canvas);
          texture.colorSpace = THREE.SRGBColorSpace;
          photoTextureCache.set(cacheKey, texture);

          if (photoTextureCache.size > 80) {
            const oldestKey = photoTextureCache.keys().next().value;
            const oldestIndex = Number(oldestKey.split(":")[0]);
            const inCurrentWall = oldestKey.endsWith(":256") &&
              wallBatch.some(photo => photo.index === oldestIndex);
            if (!inCurrentWall && oldestIndex !== activePhoto && oldestIndex !== previousPhoto) {
              photoTextureCache.get(oldestKey)?.dispose();
              photoTextureCache.delete(oldestKey);
            }
          }
          return texture;
        } finally {
          bitmap.close();
        }
      });
      photoTextureTasks.set(cacheKey, task);
      try {
        return await task;
      } finally {
        photoTextureTasks.delete(cacheKey);
      }
    }

    function loadLazyPhoto(index, cardIndex, maxEdge = 1400) {
      getLazyTexture(index, maxEdge).then((texture) => {
        if (!texture || !photoCards[cardIndex]) return;
        const card = photoCards[cardIndex];
        if (card.userData.fileIndex !== index) return;
        card.material.map = texture;
        card.material.needsUpdate = true;
        card.userData.wallTile = maxEdge <= 256;
        fitCardToTexture(card, texture);
      }).catch((error) => {
        console.warn("照片解码失败:", error);
      });
    }

    function loadFeaturedPhoto() {
      const photo = wallBatch[wallSelection];
      if (!photo || !photoCards[wallSelection]) return;
      photoCards[wallSelection].userData.fileIndex = photo.index;
      loadLazyPhoto(photo.index, wallSelection, 1400);
    }

    function preloadFeaturedPhoto() {
      const photo = wallBatch[wallSelection];
      if (!photo) return Promise.resolve(null);
      return getLazyTexture(photo.index, 1400).catch((error) => {
        console.warn("特写照片预加载失败:", error);
        return null;
      });
    }

    function createLazyPhotoCards(files) {
      clearPhotoCards();
      photoFiles = files;
      wallBatch = [];
      clearPhotoTextureCache();

      wallMode = false;
      featureMode = false;
      photoMode = false;
      currentPose = "earth";
      pendingBatchRefresh = false;
      wallSelection = 0;
    }

    function refreshRandomWallBatch() {
      clearPhotoCards();
      clearPhotoTextureCache();

      const shuffled = photoFiles.map((file, index) => ({ file, index }));
      for (let i = shuffled.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
      }
      wallBatch = shuffled.slice(0, 64);
      const centerRow = Math.floor((Math.ceil(wallBatch.length / wallColumns) - 1) / 2);
      const centerColumn = Math.floor((wallColumns - 1) / 2);
      wallSelection = Math.min(centerRow * wallColumns + centerColumn, wallBatch.length - 1);
      activePhoto = wallSelection;
      previousPhoto = 0;
      const textureTasks = [];

      for (let i = 0; i < wallBatch.length; i++) {
        const geometry = new THREE.PlaneGeometry(1.18, 0.74);
        const material = new THREE.MeshBasicMaterial({
          transparent: true,
          opacity: 0,
          side: THREE.DoubleSide
        });
        const card = new THREE.Mesh(geometry, material);
        card.userData.wallTile = true;
        card.userData.fileIndex = wallBatch[i].index;
        photoGroup.add(card);
        photoCards.push(card);

        const batchIndex = i;
        const wallCard = card;
        const fileIndex = wallBatch[i].index;
        const textureTask = getLazyTexture(fileIndex, 256).then((texture) => {
          if (photoCards[batchIndex] !== wallCard) return;
          wallCard.material.map = texture;
          wallCard.material.needsUpdate = true;
          fitCardToTexture(wallCard, texture);
        }).catch((error) => {
          console.warn("照片墙缩略图加载失败:", error);
          return null;
        });
        textureTasks.push(textureTask);
      }
      return Promise.all([...textureTasks, preloadFeaturedPhoto()]);
    }

    function clearPhotoTextureCache() {
      for (const texture of photoTextureCache.values()) {
        texture.dispose();
      }
      photoTextureCache.clear();
    }

    async function createPhotoThumbnail(file) {
      const source = await getDecodablePhotoSource(file);
      const bitmap = await createImageBitmap(source);
      try {
        const maxEdge = 256;
        const resize = Math.min(1, maxEdge / Math.max(bitmap.width, bitmap.height));
        const width = Math.max(1, Math.round(bitmap.width * resize));
        const height = Math.max(1, Math.round(bitmap.height * resize));
        const canvas = document.createElement("canvas");
        canvas.width = width;
        canvas.height = height;
        canvas.getContext("2d", { alpha: false }).drawImage(bitmap, 0, 0, width, height);
        return await new Promise((resolve, reject) => {
          canvas.toBlob(
            blob => blob ? resolve(blob) : reject(new Error("缩略图编码失败")),
            "image/jpeg",
            0.78
          );
        });
      } finally {
        bitmap.close();
      }
    }

    async function preprocessPhotoFolder(files) {
      const thumbnails = new Array(files.length);
      const failures = new Array(files.length);
      let nextIndex = 0;
      let completed = 0;
      const workerCount = Math.min(2, files.length);

      const workers = Array.from({ length: workerCount }, async () => {
        while (true) {
          const index = nextIndex++;
          if (index >= files.length) return;
          try {
            thumbnails[index] = await createPhotoThumbnail(files[index]);
          } catch (error) {
            failures[index] = error;
          }
          completed++;
          importProgressBar.value = Math.round(completed / files.length * 100);
          importProgressLabel.textContent = `正在处理照片 ${completed} / ${files.length}`;
          stateText.textContent = `正在处理照片 ${completed} / ${files.length}`;
          await new Promise(resolve => requestAnimationFrame(resolve));
        }
      });

      await Promise.all(workers);
      const successfulFiles = [];
      const successfulThumbnails = [];
      let skippedCount = 0;
      for (let index = 0; index < files.length; index++) {
        if (thumbnails[index]) {
          successfulFiles.push(files[index]);
          successfulThumbnails.push(thumbnails[index]);
        } else {
          skippedCount++;
          console.warn(`跳过无法处理的照片：${files[index].name}`, failures[index]);
        }
      }
      return {
        files: successfulFiles,
        thumbnails: successfulThumbnails,
        skippedCount
      };
    }

    function moveWallSelection(directionX, directionY) {
      if (!wallMode || !wallBatch.length) return;

      const column = wallSelection % wallColumns;
      const row = Math.floor(wallSelection / wallColumns);
      const nextColumn = column + directionX;
      const nextRow = row + directionY;
      const nextSelection = nextRow * wallColumns + nextColumn;
      const atEdge = nextColumn < 0 || nextColumn >= wallColumns ||
        nextRow < 0 || nextRow >= Math.ceil(wallBatch.length / wallColumns) ||
        nextSelection >= wallBatch.length;

      if (atEdge) {
        return;
      }

      wallSelection = nextSelection;
      activePhoto = wallSelection;
    }

    function switchPhoto(directionX = 0, directionY = 0) {
      moveWallSelection(directionX, directionY);
    }

    createPhotoCards([]);

    const photoFolderInput = document.getElementById("photoFolderInput");
    const addPhotoFolderButton = document.getElementById("addPhotoFolder");
    addPhotoFolderButton.addEventListener("click", () => photoFolderInput.click());
    photoFolderInput.addEventListener("change", async () => {
      const files = Array.from(photoFolderInput.files || [])
        .filter(file => file.type.startsWith("image/") || isHeifFile(file))
        .sort((a, b) => a.name.localeCompare(b.name, "zh-CN", { numeric: true }));
      if (!files.length) {
        stateText.textContent = "文件夹中没有照片";
        return;
      }

      fullscreenButton.disabled = true;
      addPhotoFolderButton.disabled = true;
      importProgress.hidden = false;
      importProgressBar.value = 0;
      importProgressLabel.textContent = `正在处理照片 0 / ${files.length}`;

      try {
        const processedPhotos = await preprocessPhotoFolder(files);
        if (!processedPhotos.files.length) {
          throw new Error("没有可用照片，所有照片都处理失败");
        }
        photoThumbnails = processedPhotos.thumbnails;
        createLazyPhotoCards(processedPhotos.files);
        importProgressLabel.textContent = "正在准备照片墙素材";
        importProgressBar.value = 99;
        await refreshRandomWallBatch();

        startButton.disabled = false;
        fullscreenButton.disabled = false;
        importProgressBar.value = 100;
        importProgressLabel.textContent = processedPhotos.skippedCount
          ? `处理完成 ${processedPhotos.files.length} 张，跳过 ${processedPhotos.skippedCount} 张失败照片`
          : `处理完成 ${processedPhotos.files.length} / ${files.length}`;
        stateText.textContent = processedPhotos.skippedCount
          ? `已处理 ${processedPhotos.files.length} 张，跳过 ${processedPhotos.skippedCount} 张失败照片`
          : `已处理 ${processedPhotos.files.length} 张照片`;
        setTimeout(() => importProgress.hidden = true, 1400);
      } catch (error) {
        console.error(error);
        importProgressLabel.textContent = error.message || "照片处理失败";
        stateText.textContent = error.message || "照片处理失败";
      } finally {
        addPhotoFolderButton.disabled = false;
        photoFolderInput.value = "";
      }
    });

    let targetRotationX = 0;
    let targetRotationY = 0;
    let dispersion = 0;
    let targetDispersion = 0;
    let lastAppliedDispersion = -1;
    let targetEarthScale = 1;
    let earthScale = 1;
    let photoMode = false;
    let photoBlend = 0;
    let handLandmarker = null;
    let lastVideoTime = -1;
    let lastDetectionTime = 0;
    let cameraRunning = false;

    function distance(a, b) {
      return Math.hypot(a.x - b.x, a.y - b.y);
    }

    function getHandOpenness(hand) {
      const wrist = hand[0];
      const tips = [4, 8, 12, 16, 20];
      const averageDistance = tips.reduce((sum, index) => sum + distance(hand[index], wrist), 0) / tips.length;
      return THREE.MathUtils.clamp((averageDistance - 0.14) / 0.16, 0, 1);
    }

    function getHandPose(hand, wallOpennessThreshold = 0.65) {
      const openness = getHandOpenness(hand);
      if (openness < 0.44) return "earth";

      const palmWidth = distance(hand[5], hand[17]);
      const pinchRatio = distance(hand[4], hand[8]) / Math.max(palmWidth, 0.001);
      if (pinchRatio < 0.38 && openness > 0.32) return "pinch";
      if (openness > wallOpennessThreshold) return "wall";
      return null;
    }

    function getHandScreenSize(hand) {
      const xs = hand.map(point => point.x);
      const ys = hand.map(point => point.y);
      const width = Math.max(...xs) - Math.min(...xs);
      const height = Math.max(...ys) - Math.min(...ys);
      const videoWidth = cameraPreview.videoWidth || 4;
      const videoHeight = cameraPreview.videoHeight || 3;
      return Math.hypot(width * videoWidth, height * videoHeight) /
        Math.hypot(videoWidth, videoHeight);
    }

    function getPinchPointingOrientation(hand) {
      const indexBase = hand[5];
      const indexTip = hand[8];
      const mirroredX = -(indexTip.x - indexBase.x);
      const dy = indexTip.y - indexBase.y;
      const dz = indexTip.z - indexBase.z;
      const length = Math.hypot(mirroredX, dy, dz) || 1;
      const screenAngle = Math.atan2(dy, mirroredX);

      return {
        tiltX: THREE.MathUtils.clamp(-dy / length * 1.15, -0.65, 0.65),
        tiltY: THREE.MathUtils.clamp(-mirroredX / length * 1.15, -0.65, 0.65),
        roll: THREE.MathUtils.clamp(screenAngle * 0.32, -0.42, 0.42)
      };
    }

    async function startCamera() {
      if (cameraRunning) return;
      startButton.disabled = true;
      startButton.textContent = "正在加载手势模型...";
      stateText.textContent = "正在加载...";

      try {
        const stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: "user", width: 480, height: 360 },
          audio: false
        });
        cameraPreview.srcObject = stream;
        await cameraPreview.play();

        const vision = await FilesetResolver.forVisionTasks(
          "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.18/wasm"
        );
        handLandmarker = await HandLandmarker.createFromOptions(vision, {
          baseOptions: {
            modelAssetPath:
              "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task"
          },
          runningMode: "VIDEO",
          numHands: 1,
          minHandDetectionConfidence: 0.40,
          minTrackingConfidence: 0.40
        });

        cameraRunning = true;
        startButton.style.display = "none";
        stateText.textContent = "等待手掌";
        detectHands();
      } catch (error) {
        console.error(error);
        stateText.textContent = "摄像头启动失败";
        startButton.disabled = false;
        startButton.textContent = "重新启动摄像头";
      }
    }

    function detectHands() {
      if (!cameraRunning) return;

      const now = performance.now();
      if (now - lastDetectionTime >= 1000 / 24 && cameraPreview.currentTime !== lastVideoTime) {
        lastDetectionTime = now;
        lastVideoTime = cameraPreview.currentTime;
        const result = handLandmarker.detectForVideo(cameraPreview, now);

        if (result.landmarks && result.landmarks.length) {
          const hand = result.landmarks[0];
          const palm = hand[9];
          let pose = getHandPose(hand, currentPose === "pinch" ? 0.72 : 0.65);
          if (currentPose === "wall" && pose === "earth") {
            if (wallToEarthCandidateSince === null) {
              wallToEarthCandidateSince = now;
            }
            if (now - wallToEarthCandidateSince < 250) {
              pose = null;
            } else {
              wallToEarthCandidateSince = null;
            }
          } else {
            wallToEarthCandidateSince = null;
          }
          if (currentPose === "pinch" && pose === "wall") {
            if (pinchToWallCandidateSince === null) {
              pinchToWallCandidateSince = now;
            }
            if (now - pinchToWallCandidateSince < 120) {
              pose = null;
            } else {
              pinchToWallCandidateSince = null;
            }
          } else {
            pinchToWallCandidateSince = null;
          }

          if (pose === "earth") {
            if (currentPose !== "earth" && photoFiles.length) {
              pendingBatchRefresh = true;
            }
            currentPose = "earth";
            photoMode = false;
            wallMode = false;
            featureMode = false;
            targetDispersion = 0;
            targetEarthScale = 0.78;
            targetRotationY = THREE.MathUtils.lerp(targetRotationY, (0.5 - palm.x) * 4.2, 0.22);
            targetRotationX = THREE.MathUtils.lerp(targetRotationX, (palm.y - 0.5) * 2.6, 0.22);
            targetPhotoTiltX = 0;
            targetPhotoTiltY = 0;
            targetPhotoRoll = 0;
            lastPalmX = null;
            lastPalmY = null;
            palmTravelX = 0;
            palmTravelY = 0;
            stateText.textContent = "拳头 — 地球";
          } else if (pose === "wall") {
            pendingBatchRefresh = false;
            if (currentPose !== "wall") {
              lastPalmX = palm.x;
              lastPalmY = palm.y;
              palmTravelX = 0;
              palmTravelY = 0;
              const selectedCard = photoCards[wallSelection];
              if (selectedCard?.material.map) {
                selectedCard.userData.wallTile = true;
                fitCardToTexture(selectedCard, selectedCard.material.map);
              }
            }
            currentPose = "wall";
            photoMode = true;
            wallMode = true;
            featureMode = false;
            targetDispersion = 1;
            targetEarthScale = 1.38;
            targetPhotoTiltX = 0;
            targetPhotoTiltY = 0;
            targetPhotoRoll = 0;

            if (lastPalmX === null || lastPalmY === null) {
              lastPalmX = palm.x;
              lastPalmY = palm.y;
            } else {
              palmTravelX += palm.x - lastPalmX;
              palmTravelY += palm.y - lastPalmY;
              lastPalmX = palm.x;
              lastPalmY = palm.y;

              const translationThreshold = 0.045;
              const mirroredTravelX = -palmTravelX;
              let direction = "";
              if (Math.abs(mirroredTravelX) >= translationThreshold &&
                  Math.abs(mirroredTravelX) > Math.abs(palmTravelY) * 1.1) {
                direction = mirroredTravelX < 0 ? "left" : "right";
              } else if (Math.abs(palmTravelY) >= translationThreshold &&
                         Math.abs(palmTravelY) > Math.abs(palmTravelX) * 1.1) {
                direction = palmTravelY < 0 ? "up" : "down";
              }

              if (direction && now - photoGestureTime > 240 && wallBatch.length) {
                const directionX = direction === "left" ? -1 : direction === "right" ? 1 : 0;
                const directionY = direction === "up" ? -1 : direction === "down" ? 1 : 0;
                moveWallSelection(directionX, directionY);

                photoGestureTime = now;
                palmTravelX = 0;
                palmTravelY = 0;
              }
            }
            stateText.textContent = "张开手掌 — 照片墙";
          } else if (pose === "pinch" && (currentPose === "wall" || currentPose === "pinch")) {
            if (currentPose !== "pinch") {
              currentPose = "pinch";
              photoMode = true;
              wallMode = false;
              featureMode = true;
              featureHandSizeBaseline = getHandScreenSize(hand);
              pinchOrientationBaseline = getPinchPointingOrientation(hand);
              targetFeatureZoom = 1;
              featureZoom = 1;
              activePhoto = wallSelection;
              const column = wallSelection % wallColumns;
              const row = Math.floor(wallSelection / wallColumns);
              featureStartX = (column - (wallColumns - 1) / 2) * 1.38;
              featureStartY = -((row - 3.5) * 0.86);
              switchProgress = 0;
              loadFeaturedPhoto();
            }

            photoMode = true;
            wallMode = false;
            featureMode = true;
            targetDispersion = 1;
            targetEarthScale = 1.38;

            const handSize = getHandScreenSize(hand);
            if (handSize > 0) {
              targetFeatureZoom = THREE.MathUtils.clamp(
                handSize / featureHandSizeBaseline,
                0.65,
                2.2
              );
            }

            const direction = getPinchPointingOrientation(hand);
            const relativeDirection = {
              tiltX: direction.tiltX - pinchOrientationBaseline.tiltX,
              tiltY: direction.tiltY - pinchOrientationBaseline.tiltY,
              roll: direction.roll - pinchOrientationBaseline.roll
            };
            const applyDeadZone = (value, zone = 0.035) =>
              Math.abs(value) < zone ? 0 : THREE.MathUtils.clamp(value, -0.65, 0.65);
            targetPhotoTiltX = applyDeadZone(relativeDirection.tiltX);
            targetPhotoTiltY = applyDeadZone(relativeDirection.tiltY);
            targetPhotoRoll = applyDeadZone(relativeDirection.roll, 0.03);
            stateText.textContent = "捏住 — 特写（靠近放大，远离缩小）";
          }
        } else {
          pinchToWallCandidateSince = null;
          wallToEarthCandidateSince = null;
          lastPalmX = null;
          lastPalmY = null;
          palmTravelX = 0;
          palmTravelY = 0;
        }
      }

      requestAnimationFrame(detectHands);
    }

    startButton.addEventListener("click", startCamera);

    let dragging = false;
    let lastPointerX = 0;
    let lastPointerY = 0;

    renderer.domElement.addEventListener("pointerdown", (event) => {
      dragging = true;
      lastPointerX = event.clientX;
      lastPointerY = event.clientY;
    });
    addEventListener("pointerup", () => dragging = false);
    addEventListener("pointermove", (event) => {
      if (!dragging) return;
      targetRotationY += (event.clientX - lastPointerX) * 0.006;
      targetRotationX += (event.clientY - lastPointerY) * 0.006;
      lastPointerX = event.clientX;
      lastPointerY = event.clientY;
    });

    addEventListener("resize", () => {
      camera.aspect = innerWidth / innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(innerWidth, innerHeight);
    });

    addEventListener("keydown", (event) => {
      if (event.key === "ArrowLeft") {
        switchPhoto(-1, 0);
      }
      if (event.key === "ArrowRight") {
        switchPhoto(1, 0);
      }
      if (event.key === "ArrowUp") {
        switchPhoto(0, -1);
      }
      if (event.key === "ArrowDown") {
        switchPhoto(0, 1);
      }
    });

    const clock = new THREE.Clock();
    function animate() {
      requestAnimationFrame(animate);
      const elapsed = clock.getElapsedTime();
      particleGroup.rotation.x = THREE.MathUtils.lerp(particleGroup.rotation.x, targetRotationX, 0.16);
      particleGroup.rotation.y = THREE.MathUtils.lerp(particleGroup.rotation.y, targetRotationY, 0.16);
      if (!dragging && !cameraRunning) {
        particleGroup.rotation.y += 0.0018;
      }

      dispersion = THREE.MathUtils.lerp(dispersion, targetDispersion, 0.07);
      earthScale = THREE.MathUtils.lerp(earthScale, targetEarthScale, 0.12);

      const heartbeat = Math.sin(elapsed * Math.PI * 2 * 1.15) * 0.012;

      if (Math.abs(dispersion - lastAppliedDispersion) > 0.003) {
        const positionAttribute = geometry.attributes.position;
        for (let i = 0; i < count; i++) {
          const stride = i * 3;
          const spread = 1 + dispersion * (0.12 + randomOffsets[i] * 0.46);
          positionAttribute.array[stride] = basePositions[stride] * spread;
          positionAttribute.array[stride + 1] = basePositions[stride + 1] * spread;
          positionAttribute.array[stride + 2] = basePositions[stride + 2] * spread;
        }
        positionAttribute.needsUpdate = true;
        lastAppliedDispersion = dispersion;
      }

      const photoTarget = photoMode ? 1 : 0;
      photoBlend = THREE.MathUtils.lerp(photoBlend, photoTarget, 0.14);
      material.opacity = 0.92 * (1 - photoBlend);
      atmosphere.material.opacity = 0.045 * (1 - photoBlend);
      particleGroup.scale.setScalar(earthScale * (1 + heartbeat));

      wallBlend = THREE.MathUtils.lerp(wallBlend, wallMode ? 1 : 0, 0.14);
      photoTiltX = THREE.MathUtils.lerp(photoTiltX, targetPhotoTiltX, 0.09);
      photoTiltY = THREE.MathUtils.lerp(photoTiltY, targetPhotoTiltY, 0.09);
      photoRoll = THREE.MathUtils.lerp(photoRoll, targetPhotoRoll, 0.09);
      featureZoom = THREE.MathUtils.lerp(featureZoom, targetFeatureZoom, 0.12);

      if (pendingBatchRefresh && photoBlend < 0.03 && wallBlend < 0.03) {
        pendingBatchRefresh = false;
        refreshRandomWallBatch().catch(error => {
          console.warn("随机照片批次刷新失败:", error);
        });
      }

      switchProgress = THREE.MathUtils.lerp(switchProgress, 1, 0.075);
      const switchEase = switchProgress * switchProgress * (3 - 2 * switchProgress);

      if (photoBlend > 0.001 || wallBlend > 0.001 || wallMode || featureMode) {
        photoCards.forEach((card, index) => {
        const eased = photoBlend * photoBlend * (3 - 2 * photoBlend);
        let targetX = 0;
        let targetY = 0;
        let targetZ = -2.15;
        let targetScale = 0.045;
        let targetOpacity = 0;

        if (wallMode) {
          const column = index % wallColumns - (wallColumns - 1) / 2;
          const row = Math.floor(index / wallColumns) - 3.5;
          const wallEase = wallBlend * wallBlend * (3 - 2 * wallBlend);
          targetX = column * 1.38 * wallEase;
          targetY = -row * 0.86 * wallEase;
          targetZ = THREE.MathUtils.lerp(-2.15, 0.4 - Math.abs(row) * 0.03, wallEase);
          targetScale = THREE.MathUtils.lerp(0.045, index === wallSelection ? 1.12 : 0.82, wallEase);
          targetOpacity = wallEase * (index === wallSelection ? 1 : 0.72);
        } else if (featureMode) {
          if (index === wallSelection) {
            targetX = THREE.MathUtils.lerp(featureStartX, 0, switchEase);
            targetY = THREE.MathUtils.lerp(featureStartY, 0, switchEase);
            targetZ = 3.0;
            targetScale = 1.55 * featureZoom;
            targetOpacity = eased;
          } else {
            targetX = 0;
            targetZ = -2.15;
            targetScale = 0.045;
            targetOpacity = eased * 0.04;
          }
        } else if (!wallMode && !featureMode && photoFiles.length === 0) {
          if (index === activePhoto) {
            targetX = THREE.MathUtils.lerp(switchDirection * 5.8, 0, switchEase);
            targetY = THREE.MathUtils.lerp(switchDirectionY * 4.2, 0, switchEase);
            targetZ = THREE.MathUtils.lerp(-0.8, 3.0, eased * switchEase);
            targetScale = THREE.MathUtils.lerp(0.045, 1.55, eased);
            targetOpacity = eased;
          } else if (index === previousPhoto) {
            targetX = THREE.MathUtils.lerp(0, -switchDirection * 5.8, switchEase);
            targetY = THREE.MathUtils.lerp(0, -switchDirectionY * 4.2, switchEase);
            targetZ = THREE.MathUtils.lerp(3.0, -1.2, switchEase);
            targetScale = THREE.MathUtils.lerp(1.55, 0.12, switchEase);
            targetOpacity = eased * 0.55;
          }
        }

        card.position.x = THREE.MathUtils.lerp(card.position.x, targetX, 0.09);
        card.position.y = THREE.MathUtils.lerp(card.position.y, targetY, 0.09);
        card.position.z = THREE.MathUtils.lerp(card.position.z, targetZ, 0.09);
        if (featureMode && index === wallSelection) {
          card.rotation.x = THREE.MathUtils.lerp(card.rotation.x, photoTiltX, 0.10);
          card.rotation.y = THREE.MathUtils.lerp(card.rotation.y, photoTiltY, 0.10);
          card.rotation.z = THREE.MathUtils.lerp(card.rotation.z, photoRoll, 0.10);
        } else {
          card.rotation.x = THREE.MathUtils.lerp(card.rotation.x, 0, 0.10);
          card.rotation.y = THREE.MathUtils.lerp(card.rotation.y, 0, 0.10);
          card.rotation.z = THREE.MathUtils.lerp(card.rotation.z, 0, 0.10);
        }
        card.scale.setScalar(THREE.MathUtils.lerp(card.scale.x, targetScale, 0.08));
        card.material.opacity = THREE.MathUtils.lerp(
          card.material.opacity,
          targetOpacity,
          0.09
        );
        });
      }

      renderer.render(scene, camera);
    }
    animate();
  </script>
</body>
</html>
