# Oppimispäiväkirja: Paikallinen git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet?__

Helppoa oli peruskomennot kuten git add, git commit ja git push. Vaikeinta oli ymmärtää haarojen hallinta ja yhdistämispyynnöt (pull request), koska ne vaativat useita vaiheita ja tarkkuutta. Opin parhaiten kokeilemalla käytännössä ja seuraamalla ohjeita. Esteet selvitin lukemalla virheilmoitukset ja etsimällä ratkaisuja ohjeista sekä testaamalla komentoja.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
|git init | Alustaa uuden Git-repositorion |
| git add . | Lisää kaikki muutokset staging-alueelle |
| git commit -m "viesti" | Tallentaa muutokset paikalliseen repositorioon |
| git status | Näyttää repositorion tilan|
| git push -u origin haara  | Vie haara etärepositorioon ja asettaa upstream |
|git pull | Hakee ja yhdistää etärepositoriosta muutokset |
| kirjoita tähän komento | tähän lyhyt kuvaus, mitä komento tekee |
| kirjoita tähän komento | tähän lyhyt kuvaus, mitä komento tekee |

# Oppimispäiväkirja: Hajautettu git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet, jotka vaikuttivat tehtävän suorittamiseen?__

Helppoa oli luoda tyhjä repositorio GitHubiin ja konfiguroida se paikalliseen projektiin git remote add origin -komennolla. Myös git push ja git pull tuntuivat selkeiltä, kun ymmärsin mitä ne tekevät.
Vaikeinta oli hahmottaa ero git fetch ja git pull välillä sekä se, mitä tapahtuu kun tarkastelee etähaaraa origin/master ja palaa takaisin omaan master-haaraan. Aluksi oli hämmentävää, miksi git checkout origin/master ei tee pysyvää muutosta, vaan näyttää vain etähaaran tilan.
Opin parhaiten kokeilemalla komentoja käytännössä ja seuraamalla ohjeita vaihe vaiheelta. Virheilmoitukset auttoivat ymmärtämään, mitä olin tekemässä väärin. Esteet selvitin käyttämällä git status ja git remote -v tarkistuksiin sekä hakemalla lisätietoa ohjeista ja dokumentaatiosta.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
| git remote add origin <URL> | Lisää etärepositorion nimellä origin |
| git remote -v | Näyttää etärepositorion asetukset  |
| git push -u origin master | Vie master-haara etärepositorioon ja asettaa upstream |
| git fetch | Hakee etärepositoriosta muutokset ilman yhdistämistä |
| git checkout origin/master | Siirtyy tarkastelemaan etärepositoriosta haettua haaran tilaa |
| git pull | Hakee ja yhdistää etärepositoriosta muutokset |
|git status  | Näyttää repositorion tilan |

# Oppimispäiväkirja: Git projektissa

__Mitä hyötyä voisi olla versionhallinnasta, jos kehität projektia yksin?__

Versionhallinta auttaa hallitsemaan projektin eri versioita ja varmistaa, että voin palata aiempaan toimivaan tilaan, jos jokin menee rikki. Se toimii myös varmuuskopiona, kun koodi on GitHubissa. Lisäksi commit-historia auttaa dokumentoimaan, mitä muutoksia on tehty ja miksi.

__Mitä hyötyä voisi olla versionhallinnasta, jos projektissa on useita kehittäjiä?__

Se mahdollistaa useiden kehittäjien työskentelyn samassa projektissa ilman, että tiedostot menevät sekaisin. Haarat (branches) mahdollistavat ominaisuuksien kehittämisen erillään ja yhdistämispyynnöt (pull requestit) varmistavat, että muutokset katselmoidaan ennen kuin ne menevät päähaaraan.

__Miten järjestäisit projektitiimin versionhallinnan 3-4 hengen ohjelmistoprojektikurssilla? Laadi tiimiläisille lyhyt ohje, miten projektissa toimitaan.__

-main tai master sisältää aina tuotantokelpoisen koodin
-develop sisältää testatun kokonaisuuden
-jokainen tiimiläinen tekee oman haaran ja puskee sen Githubiin
-kaikki muutokset yhdistetään develop-haaraan pull requestin kautta
-selkeät ja kuvaavat commit-viestit

__Kommenttini opintojaksosta, esim. sisällöstä, materiaalista, työmäärästä, hyödyllisyydestä, työmäärästä. Mitä toivoisit olevan enemmän, mitä vähemmän?__

Kurssin sisältöä tulen varmasti soveltamaan jatkossa eri projekteissa. Materiaali oli selkeä, mutta alussa haarojen hallinta ja PR-prosessit tuntuivat monimutkaisilta.