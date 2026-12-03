# Bot-Anglais · Labo de prononciation

Page web pour travailler la prononciation anglaise **son par son**, gratuitement et sans compte :
https://raphaelmte.github.io/Bot-Anglais/

- Reconnaissance des phonèmes dans le navigateur : modèle `wav2vec2-lv-60-espeak-cv-ft` (ONNX, via Transformers.js)
- Phonétique attendue : eSpeak NG (phonemizer.js)
- L'audio reste sur l'ordinateur : rien n'est envoyé sur un serveur.
- Reçoit les phrases à retravailler depuis le bilan de l'artifact « English Coach » (`?s=phrase1|phrase2`).

Utilisation : ouvrir la page dans Chrome ou Edge, cliquer sur « Charger le modèle » (téléchargé une fois, puis gardé en cache), autoriser le micro.
