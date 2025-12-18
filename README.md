<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Pistol Skeet Shooter</title>
    <style>
        body { margin: 0; overflow: hidden; background: #000; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        #loading-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle, #1a1a1a 0%, #000 100%);
            color: white; display: flex; flex-direction: column; 
            align-items: center; justify-content: center; z-index: 100;
        }
        #ui {
            position: absolute; top: 20px; left: 20px; color: #00ff00;
            font-size: 24px; font-weight: bold; text-shadow: 2px 2px #000;
            pointer-events: none; user-select: none;
        }
        .loader {
            border: 5px solid #333; border-top: 5px solid #00ff00;
            border-radius: 50%; width: 50px; height: 50px;
            animation: spin 1s linear infinite; margin-bottom: 20px;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        #status { color: #aaa; margin-top: 10px; }
    </style>
</head>
<body>

    <div id="loading-overlay">
        <div class="loader"></div>
        <h1 style="letter-spacing: 5px;">SYSTEM INITIALIZING</h1>
        <p id="status">Verifying Camera & MediaPipe v0.4...</p>
    </div>

    <div id="ui">SCORE: <span id="score">0</span></div>
    <video id="input_video" style="display:none" playsinline></video>

    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1646424915/hands.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

    <script>
        const status = document.getElementById('status');
        const scoreEl = document.getElementById('score');
        const overlay = document.getElementById('loading-overlay');
        let score = 0;

        // --- THREE.JS ENGINE ---
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        // Lighting
        const light = new THREE.DirectionalLight(0xffffff, 1);
        light.position.set(5, 5, 5);
        scene.add(light, new THREE.AmbientLight(0x404040));

        // Reticle & Laser
        const crosshair = new THREE.Mesh(
            new THREE.RingGeometry(0.1, 0.15, 32),
            new THREE.MeshBasicMaterial({ color: 0x00ff00, transparent: true, opacity: 0.8 })
        );
        scene.add(crosshair);

        const laserPoints = [new THREE.Vector3(0, -2, 0), new THREE.Vector3(0, 0, 0)];
        const laserGeom = new THREE.BufferGeometry().setFromPoints(laserPoints);
        const laserLine = new THREE.Line(laserGeom, new THREE.LineBasicMaterial({ color: 0xff0000 }));
        scene.add(laserLine);

        // --- GAME OBJECTS ---
        const discs = [];
        function spawnDisc() {
            const geometry = new THREE.CylinderGeometry(0.6, 0.6, 0.1, 32);
            const material = new THREE.MeshPhongMaterial({ color: 0xff5500, shininess: 100 });
            const disc = new THREE.Mesh(geometry, material);
            
            const side = Math.random() > 0.5 ? 1 : -1;
            disc.position.set(side * 15, (Math.random() - 0.5) * 10, -12);
            disc.velocity = new THREE.Vector3(-disc.position.x * 0.005, -disc.position.y * 0.005, 0);
            disc.rotation.x = Math.PI / 2;
            
            scene.add(disc);
            discs.push(disc);
        }

        for(let i=0; i<4; i++) spawnDisc();

        // --- GESTURE LOGIC ---
        let thumbWasUp = true; 

        function processHand(landmarks) {
            // Landmarks: 8 = Index Tip, 6 = Index Knuckle, 4 = Thumb Tip, 2 = Thumb Base
            const indexTip = landmarks[8];
            const indexKnuckle = landmarks[6];
            const thumbTip = landmarks[4];
            const thumbBase = landmarks[2];

            // Aiming (Mapping 0-1 to Screen Space)
            const targetX = (indexTip.x - 0.5) * -24;
            const targetY = (indexTip.y - 0.5) * -18;
            updateAim(targetX, targetY);

            // Pistol Fire Detection: Thumb moves down relative to base
            const isThumbDown = thumbTip.y > thumbBase.y;
            if (thumbWasUp && isThumbDown) {
                shoot();
            }
            thumbWasUp = !isThumbDown;
        }

        function updateAim(tx, ty) {
            let aimPos = new THREE.Vector3(tx, ty, -12);
            
            // Magnetic Snap Assist
            discs.forEach(d => {
                if (aimPos.distanceTo(d.position) < 2.5) {
                    aimPos.lerp(d.position, 0.5); 
                }
            });

            crosshair.position.copy(aimPos);
            laserLine.geometry.setFromPoints([new THREE.Vector3(0, -6, -5), aimPos]);
        }

        function shoot() {
            let hitFound = false;
            for (let i = discs.length - 1; i >= 0; i--) {
                if (crosshair.position.distanceTo(discs[i].position) < 1.0) {
                    score += 100;
                    scoreEl.innerText = score;
                    scene.remove(discs[i]);
                    discs.splice(i, 1);
                    spawnDisc();
                    hitFound = true;
                    break;
                }
            }
        }

        // --- MEDIAPIPE & CAMERA SETUP ---
        async function init() {
            try {
                if (!window.isSecureContext && window.location.hostname !== 'localhost') {
                    status.innerHTML = "❌ ERROR: Camera requires HTTPS";
                    return;
                }

                const hands = new Hands({
                    locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1646424915/${file}`
                });

                hands.setOptions({
                    maxNumHands: 1,
                    modelComplexity: 1,
                    minDetectionConfidence: 0.6,
                    minTrackingConfidence: 0.6
                });

                hands.onResults((results) => {
                    try {
                        if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {
                            processHand(results.multiHandLandmarks[0]);
                        }
                    } catch (e) { console.error("Loop Error", e); }
                });

                const videoElement = document.getElementById('input_video');
                const cameraMP = new Camera(videoElement, {
                    onFrame: async () => { await hands.send({image: videoElement}); },
                    width: 640, height: 480
                });

                status.innerText = "Starting Camera...";
                await cameraMP.start();
                overlay.style.display = 'none';
                animate();

            } catch (err) {
                status.innerHTML = `❌ CAMERA ERROR: ${err.message}`;
            }
        }

        function animate() {
            requestAnimationFrame(animate);
            discs.forEach(d => {
                d.position.add(d.velocity);
                d.rotation.z += 0.1;
                // Respawn if it flies off or gets too close
                if (Math.abs(d.position.x) < 0.2) {
                    scene.remove(d);
                    discs.splice(discs.indexOf(d), 1);
                    spawnDisc();
                }
            });
            renderer.render(scene, camera);
        }

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        init();
    </script>
</body>
</html>
