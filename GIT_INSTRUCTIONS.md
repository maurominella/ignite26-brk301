# Git workflow: fork, branch e Pull Request

Repo originale (upstream): https://github.com/microsoft/ignite26-brk301
Fork personale (origin): https://github.com/maurominella/ignite26-brk301
Clone locale: `~/git_repos/ignite26-brk301`

## Branch

| Branch | Scopo |
|---|---|
| `main` | Allineato a `upstream/main`, nessuna modifica diretta |
| `docs/wsl-setup` | Branch della PR verso `microsoft/ignite26-brk301`: ogni push aggiorna la PR |
| `mauromijob` | Lavoro personale: i push vanno solo sul fork, nessuna PR |

> Una PR segue l'**intero branch**: finché è aperta, ogni push su quel branch viene aggiunto alla PR.
> Un push su un branch senza PR aperta non crea mai una PR automaticamente.
> Regola: **un branch per ogni PR**, branch separati per il lavoro personale.

## 1. Setup iniziale (già fatto)

```bash
# Fork su GitHub (UI oppure: gh repo fork microsoft/ignite26-brk301)
cd ~/git_repos
git clone git@github.com:maurominella/ignite26-brk301.git
cd ignite26-brk301

git remote add upstream https://github.com/microsoft/ignite26-brk301.git
git fetch upstream
git remote -v   # origin = fork, upstream = microsoft
```

Se il clone SSH dà `Permission denied (publickey)`: verifica con `ssh -T git@github.com`
oppure usa l'URL HTTPS.

## 2. Creare un branch per una nuova PR

```bash
git fetch upstream
git switch -c <nome-branch> upstream/main
# ...modifiche...
git status
git diff
git add <file>
git commit -m "Descrizione imperativa della modifica"
git push -u origin <nome-branch>
```

## 3. Aprire la Pull Request

### Da GitHub

1. Vai su https://github.com/maurominella/ignite26-brk301 → **Compare & pull request**
   (oppure **Contribute → Open pull request**).
2. Verifica la direzione:
   - base repository: `microsoft/ignite26-brk301`, base: `main`
   - head repository: `maurominella/ignite26-brk301`, compare: `<nome-branch>`
3. Inserisci titolo e descrizione, lascia **Allow edits by maintainers** e clicca **Create pull request**.
4. Alla prima PR verso `microsoft/*` firma il CLA quando richiesto dal bot.

### Da terminale

```bash
gh pr create --repo microsoft/ignite26-brk301 \
  --base main --head maurominella:<nome-branch> \
  --title "Titolo della PR" \
  --body-file pr-body.md
```

Per aggiornare una PR aperta (es. dopo una review): commit + push sullo stesso branch.

## 4. Lavoro personale senza toccare la PR

Branch creato a partire dalle modifiche della PR:

```bash
git switch docs/wsl-setup
git pull
git switch -c mauromijob
git push -u origin mauromijob
git branch -vv   # mauromijob deve seguire [origin/mauromijob]
```

Da qui in poi lavorare su `mauromijob`; i push non toccano la PR.

Note:
- Una futura PR da `mauromijob` includerebbe anche i commit di `docs/wsl-setup`, finché quella PR non è mergiata.
- Per lavoro indipendente dalla PR, partire invece da `upstream/main`:
  `git switch -c <nome> upstream/main`.

## 5. Dopo il merge della PR

### Riallineare `main`

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

### Riallineare `mauromijob` (se la PR è stata mergiata con squash)

Da eseguire **prima** di cancellare `docs/wsl-setup` in locale:

```bash
git fetch upstream
git rebase --onto upstream/main docs/wsl-setup mauromijob
git push --force-with-lease
```

### Cancellare il branch della PR

```bash
git branch -d docs/wsl-setup        # usare -D se la PR è stata mergiata con squash
git push origin --delete docs/wsl-setup
```

## 6. Mantenere il fork allineato

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```
