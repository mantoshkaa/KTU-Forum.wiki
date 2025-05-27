## **Sveiki atvyke į KTU Forumo wiki!**

# **Projekto komanda**
________________
Kauno technologijos universiteto studentai:
* Akvilė Syskaitė 
* Mantas Nekrošius
* Gintarė Jasiukevičiūtė
* Gvidas Koženiauskas

# Projekto aprašymas
____________________
KTU Forumas – tai vidinis bendravimo ir diskusijų įrankis, skirtas KTU bendruomenei. Forumas sukurtas siekiant palengvinti kasdienį studentų ir dėstytojų bendravimą, žinių mainus bei bendradarbiavimą įvairiose akademinėse ir neformalaus pobūdžio temose.

## Pagrindinės forumo funkcijos ##

* Prisijungimas su individualia paskyra (tik KTU paštu)
* Vieši pokalbių kambariai, suskirstyti pagal temas:
  * Mess Hall – bendro pobūdžio pokalbiai
  * Study Hall – akademiniai pokalbiai
* Galimybė siųsti privačias žinutes tarp vartotojų
* Vartotojo profilio personalizacija (profilio nuotrauka, prisistatymas, slapyvardis)

## **Skirtingi vartotojo vaidmenys**
* Newcomer (Naujokas – be jokio aktyvumo: įrašų, žinučių)
* Member (Narys, kuris buvo bent kažkiek aktyvus)
* Regular (Reguliarus narys – bent 10 įrašų)
* Senior (Vyresnysis narys – aktyvus narys virš mėnesio)
* Expert (Ekspertas – išrinktas administratorių, aktyviai prisidedantis prie bendruomenės savo išmintimi bei iniciatyva.)
* Admin (Administratorius) 
____________________
## **Techninės detalės**

Projektas kurtas naudojant ASP.NET Core Razor Pages technologiją su C# kalba.
* Duomenų bazė: PostgreSQL + Entity Framework Core (C# ORM)
* Frontend: Razor Pages (HTML + CSS + JavaScript)
* Backend: C# (ASP.NET Core)

## **Testavimas**

<div align="center">
  <img src="https://github.com/user-attachments/assets/1eadd9aa-4842-40b8-8240-197c6241fd7a" alt="Test Image 1" width="70%" />
  <img src="https://github.com/user-attachments/assets/06ac754a-3d01-4f05-ae90-77e0a264e4b7" alt="Test Image 2" width="70%" />
  <img src="https://github.com/user-attachments/assets/c3ee01a7-9a6c-411a-9f65-d8a4ae89e015" alt="Test Image 3" width="70%" />
  <img src="https://github.com/user-attachments/assets/066046df-8b80-4f29-9810-cd58be6946e1" alt="Test Image 4" width="70%" />
  <img src="https://github.com/user-attachments/assets/44fa5480-8dc1-4f3a-9235-a821d5479b8e" alt="Test Image 5" width="70%" />
  <img src="https://github.com/user-attachments/assets/c97f5cb2-d431-4aec-83e0-308b743b8cb0" alt="Test Image 6" width="70%" />
  <img src="https://github.com/user-attachments/assets/eb403549-4394-4969-8bab-17fdb5b50452" alt="Test Image 7" width="70%" />
  <img src="https://github.com/user-attachments/assets/5b86caa0-1680-425a-8c36-288832bd0829" alt="Test Image 8" width="70%" />
</div>

## **Instrukcija vartotojui**
_____________________________
Atidaręs puslapį vartotojas privalo susikurti paskyrą, kad galėtų siųsti žinutes. Kad susikurti paskyrą vartotojas turi paspausti ant “Login” → “Create an account” ir tada įvesti norimą vardą, slaptažodį, bei elektroninį paštą ir paspausti “Register”.

<img src="https://github.com/user-attachments/assets/4255f953-51ac-4368-9bb3-aa466fdcb00f" alt="Registracija" width="60%" align="center"/>

Susikūrus paskyra vartotojas nukreipiamas į prisijugimo puslapį : 

<img width="650" alt="image" src="https://github.com/user-attachments/assets/f2d46f8f-5893-4aad-8c82-3673802109c4" />


Jeigu vartotojas pamiršta slaptažodį, jis gali paspausti "Forgot password" ir jam bus išsiunčiama slaptažodžio keitimo nuoroda:


![image](https://github.com/user-attachments/assets/5874b44c-4a7e-4d02-8df4-160c29d3b34b)


Užsiregistravus ir prisijungus galima siųsti žinutes. Tam reikia paspausti ant “Rooms” ir pasirinkti vieną iš trijų kambarių.

<img src="https://github.com/user-attachments/assets/88fbabf9-fc40-4eea-a707-d95e1dd6571e" alt="Kambario pasirinkimas" width="60%" align="center"/>

<img src="https://github.com/user-attachments/assets/41054a64-45e8-4107-a629-cbf04973147d" alt="Žinutės siuntimas" width="60%" align="center"/>

Galima atlikti 5 pagrindines funkcijas žinutėms:

<img src="https://github.com/user-attachments/assets/e0d1e980-594a-41dc-aace-fb12e2ecd214" alt="Žinučių valdymas" width="60%" align="center"/>

* Pažymėti, kad žinutė patinka
* Atsakyti į žinutę

<img src="https://github.com/user-attachments/assets/72031bea-0184-4e84-b8d8-170164ea5d56" alt="Atsakymas į žinutę" width="60%" align="center"/>

* Redaguoti savo žinutę

<img src="https://github.com/user-attachments/assets/67a139a6-68db-49a1-8dcb-f7ecb05f814b" alt="Žinutės redagavimas" width="60%" align="center"/>

* Ištrinti savo žinutę
* Peržiūrėti siuntėjo viešą profilį

Privatų savo profilį kiekvienas vartotojas gali pasiekti paspaudęs “Profile” viršuje.

<img src="https://github.com/user-attachments/assets/3d28a053-cb6c-49ea-a204-c14b2f3dd498" alt="Privatus profilis" width="60%" align="center"/>

Viešasis profilis pasiekiamas keliais būdais:

* Per kitų vartotojų žinutes
* Iš prisijungusiųjų sąrašo
* Privačiuose pokalbiuose

<img src="https://github.com/user-attachments/assets/dfb0eeb1-b827-459c-a5d0-5aba7cdae9c0" alt="Viešasis profilis" width="60%" align="center"/>

Privačias žinutes galima siųsti per ikoną dešiniajame apatiniame kampe:

<img src="https://github.com/user-attachments/assets/3e01c28c-becc-496c-b82b-cc1839dd95c0" alt="Nauja žinutė" width="60%" align="center"/>
<img src="https://github.com/user-attachments/assets/b7f281c7-bea9-4543-b162-5cd82970aae7" alt="Pokalbių sąrašas" width="60%" align="center"/>

## **Vartotojo rolės**

<img src="https://github.com/user-attachments/assets/df61d6be-38bb-4911-b967-7ef09f66cd98" alt="Vartotojų rolės" width="60%" align="center"/>

---

Jeigu nori, galiu ir `.md` failą paruošti atsisiuntimui. Pasakyk tiksliai, ar reikia.
