Activitat: Automatitza el teu repositori personal amb GitHub Actions

Objectiu: crear quatre workflows en un repositori personal i demostrar amb captures que s’han executat. Cada fitxer .yml defineix un workflow i s’ha de desar dins de .github/workflows/. 

Documentació de GitHub sobre la sintaxi dels workflows

1. Preparació

Crea un repositori personal anomenat Practica-Actions-ElTeuNom amb un fitxer README.md. i un fitxer enunciat.md (copia aquesta activitat).

A la branca main, afegeix el workflow inicial.

Comprova que s’executa i acaba en verd. Per facilitar aquesta prova, el workflow inicial s’hauria d’executar quan facis un push i quan obris o actualitzis una PR.

Conserva main com a branca estable. Per a cada repte, crea una branca nova a partir de main, obre una PR cap a main i, quan la revisió sigui correcta, fusiona-la.

Fes servir aquests noms de branca:

actions/01-manual
actions/02-check-readme
actions/03-markdownlint


2. (00-comprova-repo) Workflow inicial, proporcionat pel professor
Crea aquest fitxer:
.github/workflows/00-comprova-repo.yml




















Enganxa-hi el codi, desa els canvis i comprova l’execució a la pestanya Actions. 
Després, fes una modificació petita en una branca nova i obre una PR per veure el check en aquella PR.


3. (01-manual) Executar un workflow manualment

Busca o genera amb IA un workflow que puguis iniciar amb el botó Run workflow de la pestanya Actions. 
Ha de mostrar un missatge i indicar qui l’ha executat o en quina branca s’ha executat.

Desa’l a:
.github/workflows/01-manual.yml

Obre una PR des de actions/01-manual cap a main. 
Després de fusionar-la, executa el workflow manualment des de Actions. 
El botó per executar-lo apareix quan el workflow ja és a la branca predeterminada.
Com executar un workflow manualment


4. (02-check-readme) comprovar el README quan puges canvis

Busca o genera amb IA un workflow que s’executi quan pugis canvis a una branca. 
Ha de comprovar que README.md no està buit i que conté un títol principal.

Desa’l a:
.github/workflows/02-check-readme.yml

Obre una PR des de actions/02-check-readme cap a main. 
Comprova que el workflow s’executa i corregeix el README si el check falla.


5. (03-markdownlint) revisar el format Markdown d’una PR

Busca o genera amb IA un workflow que revisi el format dels fitxers .md quan es crea o s’actualitza una pull request. 
Pots investigar DavidAnson/markdownlint-cli2-action; la versió publicada actualment és la v25.0.0. Repositori de l’acció, versions publicades

Desa’l a:
.github/workflows/03-markdownlint.yml

Obre una PR des de actions/03-markdownlint cap a main. Si el linter assenyala problemes al Markdown, corregeix-los i comprova que el check acaba en verd.

Important: aquest tercer workflow s’incorpora a main quan fusionis la seva PR. Per provar-lo en una PR, crea després una branca de prova a partir de main, modifica un fitxer .md i obre una altra PR.

6. Com treballar amb les cerques i la IA
Per a cada workflow, desa l’enllaç a la documentació o el prompt que has utilitzat. Abans d’incorporar-lo, comprova:

Quin esdeveniment l’activa (push, pull_request o workflow_dispatch).
Què fan els seus passos i quina acció externa utilitza cada uses:.
Que no demani contrasenyes, tokens personals ni permisos d’escriptura que no necessita. GitHub recomana concedir a GITHUB_TOKEN només els permisos mínims necessaris. Bones pràctiques de seguretat


ENTREGA

Lliura un document amb captures que permetin comprovar:
1. El repositori i la branca main.
2. La carpeta .github/workflows/ i els quatre fitxers .yml.
3. Cada PR, amb la branca d’origen, main com a destinació i el resultat dels checks.
4. L’execució manual del repte 1.
5. Les execucions correctes dels reptes 2 i 3.
6. La cerca o el prompt d’IA utilitzat per a cada workflow i una explicació breu del que fa.


🟢 ÚS DE LA IA PERMÈS (NIVELL VERD): Podeu utilitzar la IA lliurement per investigar, estructurar i crear contingut. Recordeu: és obligatori adjuntar l'enllaç de l'auditoria de xat (i/o el registre de prompts) i el treball només es qualificarà un cop superada la validació posterior (defensa oral o vídeo explicatiu).
Probando el action 2
