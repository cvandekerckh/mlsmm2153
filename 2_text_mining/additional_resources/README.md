# Ressources additionnelles (optionnel)

Ce dossier contient trois notebooks **optionnels** pour aller plus loin dans votre analyse. Ils ne sont pas nécessaires pour suivre le cours : ils prolongent les exercices 6 à 9 et peuvent vous donner des idées pour votre projet.

Les numéros entre parenthèses correspondent aux numéros d'exercices utilisés dans les slides.

| Notebook | Contenu |
|---|---|
| [1_applications.ipynb](1_applications.ipynb) (exercice optionnel 10) | Quelques applications possibles du web mining sur un corpus de 4 000 critiques de films : nuages de mots et mots distinctifs, analyse de sentiment, classification supervisée, recherche sémantique. |
| [2_llm_and_audio.ipynb](2_llm_and_audio.ipynb) (exercice optionnel 11) | Utiliser un LLM avec une clé API pour traiter du texte (nettoyer, structurer, extraire des thèmes), et exploiter d'autres formats comme l'audio grâce à la transcription automatique. |
| [3_fine_tuning.ipynb](3_fine_tuning.ipynb) (exercice optionnel 12) | Le fine-tuning : comparaison de sept approches de classification de texte, du sac de mots à un transformer fine-tuné et à un LLM. |

## Avant de commencer

- **Ordre conseillé** : faites d'abord les exercices 6 à 9, puis les notebooks dans l'ordre. Le troisième reprend la tâche et les données du premier.
- **Clé API** : le deuxième notebook nécessite une clé API OpenAI, et chaque appel est payant (quelques centimes pour tout le notebook). N'écrivez jamais votre clé dans un notebook et ne la commitez jamais.
- **Temps de calcul** : le troisième notebook entraîne des transformers. Un GPU est fortement recommandé (par exemple sur Google Colab).
- **Données** : les données de ces notebooks se trouvent dans `data/2_text_mining/`.
