# Git-logg

Klistra in utskrifter och svara på frågorna. Det här är din dokumentation av dagens arbete.

## 1. Utgångsläget
Skriv ut `git log --oneline --graph --all` direkt efter att du klonat. Klistra in här:

```$ git log --oneline --graph --all
* 5a5841d (HEAD -> main, origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit

saraj@LAPTOP-SG24K4UR MINGW64 ~/OneDrive/Documents/GitHub/Sara-m5-dag09-git-grenar (main)
$ git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main

saraj@LAPTOP-SG24K4UR MINGW64 ~/OneDrive/Documents/GitHub/Sara-m5-dag09-git-grenar (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        package-lock.json

nothing added to commit but untracked files present (use "git add" to track)

saraj@LAPTOP-SG24K4UR MINGW64 ~/OneDrive/Documents/GitHub/Sara-m5-dag09-git-grenar (main)
$ 

```

## 2. Merge utan konflikt
Klistra in `git log --oneline --graph --all` efter merge:

```
*   394f030 (HEAD -> main) Merge branch 'meny-nyheter'
|\  
| * 08a3439 (meny-nyheter) Add Räkmacka to meny
* | 8430e57 Add phone number
|/  
* cc6181d docs: add initial git log documentation
* 5a5841d (origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit
```

Fråga: Vad är skillnaden mellan en *fast-forward*-merge och en merge som skapar en egen merge-commit? Svara med egna ord:
Fast-forward är när det inte har lagts till nåt på main sen jag skapade branchen. Koden från den andra branchen läggs till på main. Git flyttar pekaren längst fram. 

Om det skrivits både på main och den andra branchen går det inte att flytta fram mains pekare, utan de båda grenarna måste kopplas ihop med en merge-commit.


## 3. Konflikten
Klistra in filen med konfliktmarkörerna, precis som den såg ut innan du löste den:

```
# Öppettider

Vardagar: 07–18
<<<<<<< HEAD
Helger: 10–17
=======
Helger: 09–18
>>>>>>> oppettider-sommar
Röda dagar: stängt

```

Fråga: Vad betyder: 
`<<<<<<< HEAD` Här börjar den version jag står på, Main i det här fallet. 
`=======` Det här skiljer de två verionerna åt.
`>>>>>>> grennamn` Här avslutas den andra versionen, den jag försökte lägga till i main. Grennamn rod-dag-sen.

Hur löste du den, och varför blev det så?
Jag valde incoming change. När jag klickade på valet försvann alla `<<<<<<< HEAD`, `=======` och `>>>>>>>`.
Det blev en konflikt eftersom jag hade ändrat på samma kod i två olika grenar. Jag var vungen att välja det alternativ som var bäst. 

## 4. Ångra
Vad är skillnaden mellan 
`git restore` Ångrar ändringar som inte är committade. Ändringen sparas inte i historiken.
`git revert` Tar bort ändringar från tidigare commit, skapar en ny och behåller historiken. Funkar om man pushat.
`git reset` Flyttar HEAD, pekaren, bakåt till en tidigare commit. Förändrar historiken. Funkar inte om man redan pushat. 
Vilken är säkrast när ändringen redan är pushad?
`git revert`, historiken finns kvar, mindre risk att förstöra för andra, eller för sig själv. 

## 5. Pull request
Länk till din pull request (på ditt eget repo):
https://github.com/TsarSara/Sara-m5-dag09-git-grenar/pull/1 

## 6. Reflektion
Vad är det värsta som kan hända om man kör `git push --force` på en gren som andra använder?

Det kan göra så att de andras kod försvinner från den gemensamma branchen. Deras committs kan skrivas över. 

Steg 8.
.env kan innehålla information som man inte vill ska bli synlig för obehöriga. Det kan tex vara API-nycklar och lösenord. Om du gör en commit så kan den hemliga informationen läcka eftersom innehållet sparas i Git historiken. Pushar du upp detta till GitHub kan andra få tillgång till innehållet även om du tagit bort .env. 


