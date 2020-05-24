*sauvegarde les données encodées dans notre db de démo:*

`python3 manage.py dumpdata produits --indent 4 -o produits/fixtures/demo.json`

`python3 manage.py dumpdata news --indent 4 -o news/fixtures/demo.json`

*Dans bashrc macro pour reset la db quand changement dans le code:*
```
function resetboulangerie() {
    sudo mysqladmin drop projetBoulangerie -f && \
    sudo mysqladmin create projetBoulangerie && \
    python3 manage.py migrate && \
    python3 manage.py createsuperuser --username flo --email theysflorent@gmail.com --skip-checks && \
    python3 manage.py loaddata demo.json
}
```