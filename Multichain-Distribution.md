
---

# 🛠️ Comment mettre à jour la page wiki

### Méthode 1 — Interface web (simple)
1) Ouvre la page : `https://github.com/iobeatss/treasury/wiki/Multichain-Distribution`  
2) Clique **Edit** (crayon).  
3) Remplace tout par le **bloc ci-dessus**.  
4) **Summary** : `Update: Multichain Distribution (10B per chain, total 50B)` → **Save Page**.

### Méthode 2 — Via Git (wiki en dépôt)
```bash
# Cloner le wiki
git clone https://github.com/iobeatss/treasury.wiki.git
cd treasury.wiki

# Éditer la page
$EDITOR "Multichain-Distribution.md"   # colle le nouveau contenu

# Commit + push
git add Multichain-Distribution.md
git commit -m "docs(wiki): update Multichain Distribution to 10B per chain (total 50B)"
git push
