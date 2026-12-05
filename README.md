# modeles-3d

Personnage 3D en pose T au format `.glb`, livré avec un mini-projet Godot 4 prêt à ouvrir.

## Ouvrir dans Godot 4 (4.2, 4.3, 4.4, 4.5+)

1. Téléchargez tout le contenu de ce dépôt (bouton vert **Code → Download ZIP**, ou la PR #1).
2. Ouvrez **Godot 4.x** → onglet **Importer** → sélectionnez le fichier `project.godot` de ce dossier → **Importer & éditer**.
3. Au premier appel, Godot importe automatiquement `personnage_pose_T.glb`.
4. Appuyez sur **F5** (ou le bouton ▶) : la scène `personnage.tscn` affiche le personnage avec caméra, lumière et sol.

## Utiliser le modèle dans un autre projet Godot

Copiez simplement `personnage_pose_T.glb` dans le dossier de votre projet (`res://`).
Il apparaît immédiatement dans le dock **Système de fichiers** : glissez-le dans votre scène 3D.

## Le fichier GLB seul

- `personnage_pose_T.glb` : 390 Ko, 65 objets, matériaux PBR (t-shirt noir, jean bleu, ceinture noire, baskets noires à semelle blanche, cheveux noirs bouclés, peau claire)
- Origine au sol, axe Y vertical, hauteur 1,82 m, envergure 1,58 m (bras en pose T)
- Compatible aussi avec Blender, Unity, three.js, etc.
