<!DOCTYPE html>
<html lang="fr">
    <head>
        <meta charset="utf-8">
        <title>aventure</title>
    </head>
    <body>
        <canvas id= "jeu"></canvas>
        <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
        <script>
            const scene= new THREE.Scene();
            scene.background= new THREE.Color(0x87CEEB);
            const camera= new THREE.PerspectiveCamera(75, window.innerWidth /window.innerHeight, 0.1, 1000);
            const renderer= new THREE.WebGLRenderer({canvas: document.getElementById("jeu"), antialias: true
                });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.shadowMap.enabled = true;
            const lumiere= new THREE.HemisphereLight(0xffffff, 0x444444, 2);
            const soleil= new THREE.DirectionalLight(0xffffff, 2);
            scene.add(lumiere);
            scene.add(soleil);
            soleil.position.set(50, 100, 50);
            const geoTerrain= new THREE.PlaneGeometry(200, 200, 100, 100);
            const materiauTerrain= new THREE. MeshStandardMaterial({color:0x55aa33});
            const terrain= new THREE.Mesh(geoTerrain, materiauTerrain);
            terrain.rotation.x= -Math.PI/2;
            scene.add(terrain);
            terrain.castShadow= true;
            terrain.receiveShadow= true;
            const positions= terrain.geometry.attributes.position;
            for (let i= 0; i< positions.count;i++) {
                positions.setZ(i, (Math.sin(positions.getX(i) * 0.08) + Math.cos(positions.getY(i) * 0.06)) * 2);
                }
            positions.needsUpdate = true;
            terrain.geometry.computeBoundingSphere();
            terrain.geometry.computeVertexNormals();
            const colline = new THREE.Mesh(new THREE.SphereGeometry(12, 32, 16), new THREE.MeshBasicMaterial({color: 0x4f9b38}));
            camera.position.set(0, 12, 25);
            camera.lookAt(0, 0, 0);
            scene.add(colline);
            colline.position.set(-20, 5, -15);
            const colline2 = new THREE.Mesh(new THREE.SphereGeometry(16, 32, 16), new THREE.MeshBasicMaterial({color: 0x6da84f}));
            scene.add(colline2);
            colline2.position.set(25, 7, -25);
            const montagne = new THREE.Mesh(new THREE.ConeGeometry(15, 30, 6), new THREE.MeshBasicMaterial({color:0x71899e}));
            scene.add(montagne);
            montagne.position.set(0, 15, -45);
            const montagne2= new THREE.Mesh(new THREE.ConeGeometry(11, 23, 6), new THREE.MeshBasicMaterial({color:0x91a9bd}));
            scene.add(montagne2)
            montagne2.position.set(22, 11.5, -40);
            renderer.render(scene, camera);
        </script>
    </body>
