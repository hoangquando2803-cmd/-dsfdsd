<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Mini 3D Football Game</title>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            font-family: Arial, sans-serif;
            background: #111;
            color: #fff;
            user-select: none;
        }
        #ui {
            position: absolute;
            top: 10px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 24px;
            font-weight: bold;
            background: rgba(0, 0, 0, 0.6);
            padding: 10px 20px;
            border-radius: 8px;
            border: 2px solid #444;
        }
        #instructions {
            position: absolute;
            bottom: 10px;
            left: 10px;
            background: rgba(0, 0, 0, 0.7);
            padding: 10px;
            border-radius: 5px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <div id="ui">Tỷ số: Đỏ 0 - 0 Xanh</div>
    <div id="instructions">
        <b>Điều khiển:</b><br>
        W, A, S, D: Di chuyển cầu thủ (Đỏ)<br>
        Space: Sút bóng
    </div>

    <!-- Tải thư viện Three.js từ CDN -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

    <script>
        // Khởi tạo Scene, Camera và Renderer
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x87ceeb); // Trời xanh

        const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.set(0, 20, 25);
        camera.lookAt(0, 0, 0);

        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        // Ánh sáng
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
        scene.add(ambientLight);

        const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
        dirLight.position.set(20, 40, 20);
        scene.add(dirLight);

        // Sân bóng
        const fieldGeo = new THREE.PlaneGeometry(40, 60);
        const fieldMat = new THREE.MeshBasicMaterial({ color: 0x2e8b57 });
        const field = new THREE.Mesh(fieldGeo, fieldMat);
        field.rotation.x = -Math.PI / 2;
        scene.add(field);

        // Khung thành đơn giản
        const goalGeo = new THREE.BoxGeometry(10, 4, 2);
        const goalMat = new THREE.MeshBasicMaterial({ color: 0xffffff, wireframe: true });
        const goal = new THREE.Mesh(goalGeo, goalMat);
        goal.position.set(0, 2, -29);
        scene.add(goal);

        // Cầu thủ (Đội Đỏ - Người điều khiển)
        const playerGeo = new THREE.CapsuleGeometry(1, 2, 4, 8);
        const playerMat = new THREE.MeshLambertMaterial({ color: 0xff0000 });
        const player = new THREE.Mesh(playerGeo, playerMat);
        player.position.set(0, 1, 10);
        scene.add(player);

        // Quả bóng
        const ballGeo = new THREE.SphereGeometry(0.6, 16, 16);
        const ballMat = new THREE.MeshLambertMaterial({ color: 0xffffff });
        const ball = new THREE.Mesh(ballGeo, ballMat);
        ball.position.set(0, 0.6, 5);
        scene.add(ball);

        // Biến trạng thái trò chơi
        let ballVel = { x: 0, z: 0 };
        let scoreRed = 0, scoreBlue = 0;
        const keys = {};

        // Lắng nghe bàn phím
        window.addEventListener('keydown', (e) => { keys[e.code] = true; });
        window.addEventListener('keyup', (e) => { keys[e.code] = false; });

        // Vòng lặp game (Game Loop)
        function animate() {
            requestAnimationFrame(animate);

            // Điều khiển cầu thủ
            const speed = 0.2;
            if (keys['KeyW']) player.position.z -= speed;
            if (keys['KeyS']) player.position.z += speed;
            if (keys['KeyA']) player.position.x -= speed;
            if (keys['KeyD']) player.position.x += speed;

            // Giới hạn trong sân
            player.position.x = Math.max(-19, Math.min(19, player.position.x));
            player.position.z = Math.max(-29, Math.min(29, player.position.z));

            // Sút bóng bằng phím Space
            const dist = player.position.distanceTo(ball.position);
            if (dist < 2) {
                if (keys['Space']) {
                    ballVel.x = (ball.position.x - player.position.x) * 0.5;
                    ballVel.z = -0.8; // Sút về phía trước (khung thành đối phương)
                } else {
                    // Đẩy bóng đi theo cầu thủ khi chạm vào
                    ball.position.x = player.position.x;
                    ball.position.z = player.position.z - 1.5;
                }
            }

            // Di chuyển bóng theo vận tốc
            ball.position.x += ballVel.x;
            ball.position.z += ballVel.z;
            ballVel.x *= 0.95; // Giảm tốc ma sát
            ballVel.z *= 0.95;

            // Kiểm tra vào bàn thắng
            if (ball.position.z < -28 && Math.abs(ball.position.x) < 5) {
                scoreRed++;
                document.getElementById('ui').innerText = `Tỷ số: Đỏ ${scoreRed} - ${scoreBlue} Xanh`;
                // Đặt lại vị trí bóng
                ball.position.set(0, 0.6, 0);
                ballVel.x = 0;
                ballVel.z = 0;
            }

            renderer.render(scene, camera);
        }

        animate();
    </script>
</body>
</html>
