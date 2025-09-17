# Heart-<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <title>Heart with Animated Text</title>
    <style>
        body { margin: 0; overflow: hidden; background: black; }
    </style>
</head>
<body>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r152/three.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://threejs.org/examples/js/loaders/FontLoader.js"></script>
    <script src="https://threejs.org/examples/js/geometries/TextGeometry.js"></script>

    <script>
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
        camera.position.z = 5;

        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        const ambientLight = new THREE.AmbientLight(0xffffff, 1);
        scene.add(ambientLight);

        const x = 0, y = 0;
        const heartShape = new THREE.Shape();
        heartShape.moveTo(x, y + 1);
        heartShape.bezierCurveTo(x + 1.5, y + 1.5, x + 1.5, y - 0.5, x, y - 1.5);
        heartShape.bezierCurveTo(x - 1.5, y - 0.5, x - 1.5, y + 1.5, x, y + 1);

        const geometry = new THREE.ShapeGeometry(heartShape);
        const material = new THREE.MeshPhongMaterial({ color: 0xff0000, shininess: 100 });
        const heartMesh = new THREE.Mesh(geometry, material);
        scene.add(heartMesh);

        const loader = new THREE.FontLoader();
        loader.load('https://threejs.org/examples/fonts/helvetiker_regular.typeface.json', function(font) {
            const textGeometry = new THREE.TextGeometry('daxita', {
                font: font,
                size: 0.4,
                height: 0.05,
                curveSegments: 12,
                bevelEnabled: true,
                bevelThickness: 0.02,
                bevelSize: 0.03,
                bevelSegments: 5
            });

            const textMaterial = new THREE.MeshPhongMaterial({ color: 0xffffff });
            const textMesh = new THREE.Mesh(textGeometry, textMaterial);

            textGeometry.computeBoundingBox();
            const bbox = textGeometry.boundingBox;
            const textWidth = bbox.max.x - bbox.min.x;
            textMesh.position.set(-textWidth / 2, 0, 0.1);

            heartMesh.add(textMesh);
        });

        gsap.fromTo(scene.rotation, {
            y: -0.1,
            x: -0.05
        }, {
            y: 0.1,
            x: 0.05,
            repeat: -1,
            yoyo: true,
            ease: 'power1.inOut',
            duration: 4
        });

        function animate() {
            requestAnimationFrame(animate);
            renderer.render(scene, camera);
        }
        animate();

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth/window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
    </script>
</body>
</html>
