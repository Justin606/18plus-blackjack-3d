# 18+ 3D Blackjack Prototype

Playable Three.js blackjack with placeholder dealer and clothing layer system.

## How to upgrade to realistic models
1. Create or generate a realistic female character in Daz 3D or an AI 3D tool (Meshy, Tripo, etc.).
2. Export separate clothing meshes (or use blendshapes).
3. Export as GLTF/GLB.
4. Load with `GLTFLoader` in Three.js and replace the geometric placeholder group.
5. Map clothing pieces to the `clothingLayers` array so visibility toggles still work on wins.

## Hosting
Static site – ready for Netlify.
