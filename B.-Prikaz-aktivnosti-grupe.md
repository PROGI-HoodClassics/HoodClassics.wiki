# **Sljedeći koraci**
* Deployment je trebao biti izveden prije isteka roka za predaju, ali to nije bilo moguće jer nismo uspjeli postići da github actioni (pokazani na CROZ predavanju) prorade. Može se vidjeti u github repozitoriju da smo pokušavali pokrenuti te actione. Također se može vidjeti da smo u main branchu dodali docker fileove potrebne za deployment. Također smo uspjeli napraviti Postgre bazu podataka preko besplatne Render trial verzije, no to ne možemo pokazati na wiki-u. Odlučili smo kako bi pokazali funkcionalnost koju smo postigli dosad, na dev branch pushati backend kod sa statičkim fileovima frontenda, upute za pokretanje toga se nalaze u README-u na tom branchu.
* ClientSecret i ClientId koji su vezani za korisnika google oauth servera za autentikaciju nije moguće uploadati na github iz sigurnosnih razloga (github to ne dozvoljava), trebalo bi ih se ubaciti u bazu podataka te su potrebni za samu OAuth autentikaciju
# Dnevnik sastajanja

**1. sastanak**
* *Datum*: 14. listopada 2024.
* *Prisustvovali*: H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, D. Strmečki
* *Teme sastanka*:
* uspostavljena Discord I Whatsapp grupa svih članova  tima
 	*  inicijalne ideje za temu našeg projekta

**2. sastanak**
* *Datum:* 15. listopada 2024.
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki
* *Teme sastanka:*
    * dogovaranje teme za projekt
    * sastavljanje kratkog plana projekta za predlaganje teme profesoru
	* inicijalna  raspodjela uloga unutar tima

**3. sastanak**
* *Datum:* 21. listopada 2024.
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki
* *Teme sastanka:*
    * raspravljanje o detaljima projekta
    * predstavljanje dijagrama profesoru i demonstartoru
    * konzutacije sa profesorom i demonstratorom

**4. sastanak**
* *Datum:* 25. listopada 2024.
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki
* *Teme sastanka:*
    * osnovni funkcijski zahtjevi
    * ideje za nefunkcijske zahtjeve

**5. sastanak**
* *Datum:* 28. listopada 2024.
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki
* *Teme sastanka:*
    * prezentiranje funkcijskih zahtjeva
    * konzutacije sa profesorom i demonstratorom

**6. sastanak**
* *Datum:* 4. studenog  2024.
* *Prisustvovali:* H. Radoš, M. Piskač, D. Strmečki
* *Teme sastanka:*
    * prezentiranje napretka sa projektom
    * konzutacije sa profesorom i demonstratorom

**7. sastanak**
* *Datum:* 8. studenog 2024.
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki
* *Teme sastanka:*
    * daljnja raspodjela poslova koji su ostali 
    * dogovor za dijelove projekta koje planiramo završiti u prvom ciklusu

**8. sastanak**
* *Datum:* 11. studenog 2024.
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki
* *Teme sastanka:*
    * prezentiranje dosadašnjeg napretka projekta

**9. sastanak**  
* *Datum:* 15. studenog 2024.  
* *Prisustvovali:* H. Radoš, I. Bevanda  
* *Teme sastanka:*  
  * Deploy aplikacije  
  * dogovor vezan uz Google Secrets  
  * Spajanje backend i frontend dijelova aplikacije  

**10. sastanak** 
* *Datum:* 5. prosinca 2024.  
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki  
* *Teme sastanka:*  
  * Dovršavanje radova za prvi ciklus nastave  
  * Provjera deploymenta aplikacije

**11. sastanak**  
* *Datum:* 9. prosinca 2024.  
* *Prisustvovali:* H. Radoš  
* *Teme sastanka:*  
  * konzultacije s profesorom vezane uz bodove za tim 

**12. sastanak**  
* *Datum:* 9. prosinca 2024.  
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki  
* *Teme sastanka:*  
  * Raspodjela bodova po članovima tima  

**13. sastanak**  
* *Datum:* 16. prosinca 2024.  
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki  
* *Teme sastanka:*  
  * Online konzultacije s profesorom  

**14. sastanak**  
* *Datum:* 21. prosinca 2024.  
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki  
* *Teme sastanka:*  
  * Revizija podjele poslova projekta  
  * Priprema za demonstraciju alfa verzije  
  * Analiza napretka u prvom ciklusu nastave  
  * Dinamičko ponašanje aplikacije, razmještaj komponenti, usklađivanje dokumentacije i ispitivanje aplikacije  

**15. sastanak**  
* *Datum:* 6. siječnja 2025.  
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki  
* *Teme sastanka:*  
  * Implementacija praćenja lokacije korisnika  
  * Poboljšanje autorizacije  
  * Dogovor o funkcionalnostima alfa verzije aplikacije:  
    - Registracija, prikaz karte, objave na karti  
    - Određivanje statusa korisnika (turist/lokalac)  
  * Planiranje za preostale funkcionalnosti (sustav tagova, prijave korisnika, potencijalna nova funkcionalnost „upit“)  

**16. sastanak**  
* *Datum:* 7. siječnja 2025.  
* *Prisustvovali:* H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki  
* *Teme sastanka:*  
  * Konzultacije s profesorom o demonstraciji alfa verzije aplikacije  
  * Komentari na sigurnosne aspekte:  
    - Uvođenje dodatnih sigurnosnih mjera u autentifikaciju korisnika  
  * Ubrzavanje razvoja backend dijela  
  * Razgovor o dodatnim funkcionalnostima aplikacije:  
    - Zoom mape  
    - Dodavanje lajkova i potencijalno rangiranje objava


# **Plan rada**

| **Zadatak** | **Rok** | **Zaduženi** | **Status** |  
|-------------|----------|--------------|------------|  
| Tema projekta | 15.10.2024. | Cijeli tim | Odrađeno |  
| Dijagrami obrazaca uporabe | 21.10.2024. | H. Radoš | Odrađeno |  
| Nabrajanje funkcijskih zahtjeva | 28.10.2024. | Cijeli tim | Odrađeno |  
| Planiranje dizajna | 27.10.2024. | Frontend podtim | Odrađeno |  
| Sekvencijski dijagrami | 4.11.2024. | D. Strmečki | Odrađeno |  
| Priprema za prezentiranje napretka | 11.11.2024. | Cijeli tim | Odrađeno |  
| Izrada početne stranice | 1.11.2024. | Frontend podtim | Odrađeno |  
| Spajanje s bazom podataka | 20.11.2024. | H. Radoš | Odrađeno |  
| Implementacija interaktivne karte s pinovima | 12.1.2025. | Backend podtim | Odrađeno  |  
| Dizajn i razvoj registracije korisnika | 12.1.2025. | Backend podtim | Odrađeno  |  
| Kreiranje sustava za objave i tagove | 12.1.2025. | Backend podtim | U tijeku |  
| Moderatorski sustav | 13.1.2025. | Backend podtim | U tijeku |  
| Testiranje alfa verzije aplikacije | 12.1.2025. | Cijeli tim | Planirano |  
| Implementacija osnovnih funkcionalnosti alfa verzije (registracija, prikaz karte, objave) | 13.1.2025. | Cijeli tim | Planirano |  
| Implementacija sustava za pretragu objava po tagovima | 16.1.2025. | Backend podtim | Planirano |  
| Implementacija dodatnih funkcionalnosti (zoom, lajkanje, prijave) | 18.1.2025. | Backend i frontend podtimovi | Planirano |  
| Testiranje finalne verzije aplikacije | 13.1.2025. | Cijeli tim | Planirano |  
| Provjera finalne verzije projekta | 18.1.2025. | Cijeli tim | Planirano |  

### **Napomena:**
- **Cijeli tim**: H. Radoš, I. Bevanda, D. Ćubelić, J. Borić, M. Piskač, D. Strmečki  
- **Frontend podtim**: J. Borić, M. Piskač  
- **Backend podtim**: I. Bevanda, D. Ćubelić  


# **Tablica aktivnosti**

Tablica aktivnosti prikazuje koliko je svaki član tima pridonio kojoj aktivnosti. Vrijednosti su izražene u u satima i svatko ih zapisuje za sebe.

| aktivnosti | I. Bevanda | J. Borić | D. Ćubelić | M. Piskač | H. Radoš | D. Strmečki |
| -------- | ------- | ------- | ------- | ------- | ------- | ------- |
| Upravljanje projektom | 0 | 0 | 0 | 0 | 10 | 0 |  
| Opis projektnog zadatka | 2 | 2 | 2 | 2 | 2 | 2  |  
| Funkcionalni zahtjevi | 1 | 1 | 0 | 1 | 1 | 1 |  
| Opis pojedinih obrazaca | 0 | 0 | 0 | 0 | 0 | 0 |  
| Dijagram obrazaca | 0 | 0 | 0 | 0 | 4 | 0 |  
| Sekvencijski dijagrami | 0 | 0 | 0 | 0 | 0 | 2 |  
| Opis ostalih zahtjeva | 0 | 0 | 0 | 0 | 0 | 2 |  
| Opis projekta | 0 | 0 | 0 | 0 | 0 | 4 |
| Arhitektura i dizajn sustava| 4 | 0 | 0 | 0 | 0 | 0 |  
| Baza podataka | 0 | 0 | 0 | 0 | 3 | 0 |  
| Dijagram razreda | 0 | 0 | 1 | 0 | 0 | 0 |  
| Dijagram stanja | 0 | 0 | 0 | 0 | 0 | 0 |  
| Dijagram aktivnosti | 0 | 0 | 0 | 0 | 0 | 0 |  
| Dijagram komponenti | 0 | 0 | 0 | 0 | 0 | 0 |  
| Korištene tehnologije i alati | 7 | 0 | 7 | 0 | 0 | 0 |  
| Ispitivanje programskog rješenja | 2 | 0 | 0 | 0 | 7 | 0 |  
| Dijagram razmještaja | 0 | 0 | 0 | 0 | 0 | 0 |  
| Upute za puštanje u pogon | 1 | 0 | 0 | 0 | 1 | 0 |  
| Dnevnik sastajanja | 0 | 0 | 0 | 0 | 0 | 2 |  
| Zaključak i budući rad | 0 | 0 | 0 | 0 | 0 | 0 |  
| Popis literature | 1 | 0 | 0 | 0 | 0 | 0 |  
| izrada aplikacije | 10 | 10 | 0 | 10 | 0 | 0 |  
| izrada početne stranice | 0 | 4 | 0 | 3 | 0 | 0 |  
| izrada login i register stranice | 0 | 2 | 0 | 3 | 1 | 0 |
| izrada komponenti za frontend | 0 | 2 | 0 | 2 | 1 | 0 |
| implementacija dizajna | 0 | 2 | 0 | 2 | 0 | 0 |
| izrada baze podataka | 0 | 0 | 0 | 0 | 0 | 0 |  
| spajanje s bazom podataka | 2 | 0 | 2 | 0 | 0 | 0 |  
| dokumentiranje plana projekta i uključenosti | 0 | 0 | 0 | 0 | 0 | 2 |
