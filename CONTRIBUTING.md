# Directives de Contribution pour NovaFused™

Merci de considérer une contribution à NovaFused™. Votre aide est essentielle pour construire un projet d'excellence.

En participant, vous acceptez de vous conformer à notre Code de Conduite (à définir).

## Comment Contribuer

* **Rapports de Bugs :** Assurez-vous d'inclure les étapes pour reproduire le bug, la version de NovaFused™, et la version d'Android/Termux.
* **Suggestions de Fonctionnalités :** Ouvrez une "issue" en décrivant clairement la fonctionnalité, le problème qu'elle résout, et sa valeur ajoutée.

## Processus de Pull Request (PR)

1.  Assurez-vous que tout travail de développement est lié à une "issue" existante.
2.  Forkez le dépôt et créez votre branche à partir de `main` (ex: `feat/nouvelle-fonctionnalite` ou `fix/bug-critique`).
3.  Assurez-vous que votre code respecte nos standards de style.
4.  Mettez à jour le `README.md` ou la documentation si vos changements l'impactent.
5.  Soumettez votre PR vers `main` et liez-la à l'issue correspondante.

## Standards d'Ingénierie

### Style de Code

* Nous utilisons **Prettier** pour un formatage de code automatique et cohérent. Veuillez l'exécuter avant de commiter vos changements.

### Convention de Message de Commit

* Nous suivons la spécification **Conventional Commits**. Chaque message de commit doit être structuré comme suit :

    ```
    <type>(<scope>): <subject>
    <BLANK LINE>
    <body>
    <BLANK LINE>
    <footer>
    ```

* **Types :** `feat` (nouvelle fonctionnalité), `fix` (correction de bug), `docs` (documentation), `style` (formatage), `refactor`, `test`, `chore` (maintenance).
* **Exemple :**
    ```
    feat(api): Add PayPal transaction verification endpoint

    Implements the server-side logic to receive and verify a webhook
    from the PayPal API after a successful transaction. This allows
    NovaCore to update user permissions in real-time.
    ```

