## **Sveiki atvyke į KTU Forumo wiki!**

# **Projekto komanda**
________________
Kauno technologijos unversiteto studentai:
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
* Mess Hall – bendro pobūdžio pokalbiai, Study Hall - akademiniai pokalbiai.
* Galimybė siųsti privačias žinutes tarp vartotojų
* Vartotojo profilio personalizacija (profilio nuotrauka, prisistatymas, slapyvardis)

## **Skirtingi vartotojo vaidmenys**
* Newcomer (Naujokas - be jokio aktyvumo: įrašo, žinučių)
* Member (Narys, kuris buvo bent kažkiek aktyvus)
* Regular (Reguliarus narys - bent 10 įrašų)
* Senior (Vyresnysis narys - aktyvus narys virš mėnesio)
* Expert (Ekspertas - išrinktas administratorių, aktyviai prisidedantis prie bendruomenės savo išmintimi bei iniciatyva.)
* Admin (Administratorius) 
____________________
## **Techninės detalės**

Projektas kurtas naudojant ASP.NET Core Razor Pages technologiją su C# kalba.
* Duomenų bazė: PostgreSQL + Entity Framework Core (C# ORM)
* Frontend: Razor Pages (HTML + CSS + JavaScript)
* Backend: C# (ASP.NET Core)

## **Testavimas**

<div style="text-align: center;">
  <img src="https://github.com/user-attachments/assets/1eadd9aa-4842-40b8-8240-197c6241fd7a" alt="image" style="width: 400px; display: block; margin: 0 auto;" />
  <img src="https://github.com/user-attachments/assets/06ac754a-3d01-4f05-ae90-77e0a264e4b7" alt="image" style="width: 400px; display: block; margin: 0 auto;" />
  <img src="https://github.com/user-attachments/assets/c3ee01a7-9a6c-411a-9f65-d8a4ae89e015" alt="image" style="width: 400px; display: block; margin: 0 auto;" />
  <img src="https://github.com/user-attachments/assets/066046df-8b80-4f29-9810-cd58be6946e1" alt="image" style="width: 400px; display: block; margin: 0 auto;" />
  <img src="https://github.com/user-attachments/assets/44fa5480-8dc1-4f3a-9235-a821d5479b8e" alt="image" style="width: 400px; display: block; margin: 0 auto;" />
  <img src="https://github.com/user-attachments/assets/c97f5cb2-d431-4aec-83e0-308b743b8cb0" alt="image" style="width: 400px; display: block; margin: 0 auto;" />
  <img src="https://github.com/user-attachments/assets/eb403549-4394-4969-8bab-17fdb5b50452" alt="image" style="width: 400px; display: block; margin: 0 auto;" />
  <img src="https://github.com/user-attachments/assets/5b86caa0-1680-425a-8c36-288832bd0829" alt="image" style="width: 400px; display: block; margin: 0 auto;" />
</div>


## **Instrukcija vartotojui**
_____________________________
Atidaręs puslapį vartotojas privalo susikurti paskyrą, kad galėtų siųsti žinutes. Kad susikurti paskyrą vartotojas turi paspausti ant “Login” ---> “Create an account” ir tada įvesti norimą vardą, slaptažodį, bei elektroninį paštą ir paspausti “Register”. Jei tai jau registruotas vartotojas, galima prisijungti. 
<img width="460" alt="image" src="https://github.com/user-attachments/assets/4255f953-51ac-4368-9bb3-aa466fdcb00f" />
Užsiregistravus ir prisijungus galima siųsti žinutes. Tam reikia paspausti ant “Rooms” ir pasirinkti vieną iš trijų kambarių (Šiuo atvejų paspaudžiama ant “Mess Hall” kortelės). Paspaudus ant kortelės matomos praeities žinutės (jei jų yra), bei naujos žinutės laukelis, kur galima įrašyti savo norimą žinutę ir paspausti “Send” arba klaviatūros klavišą ”Enter”. Išsiųsta žinutė atsiras iššiustų žinučių laukelyje. 

<img width="473" alt="image" src="https://github.com/user-attachments/assets/88fbabf9-fc40-4eea-a707-d95e1dd6571e" />

![image](https://github.com/user-attachments/assets/41054a64-45e8-4107-a629-cbf04973147d)

Galima atlikti 5 penkias pagrindines funkcijas žinutėms:

![image](https://github.com/user-attachments/assets/e0d1e980-594a-41dc-aace-fb12e2ecd214)

* Pažymėti, kad žinutė patinka (“like” mygtukas)
* Atsakyti į kito vartotojo arba į savo žinutę

![image](https://github.com/user-attachments/assets/72031bea-0184-4e84-b8d8-170164ea5d56)

Čia, įvedus atsakymo žinutę ir paspaudus “Send” arba klaviatūros mygtuką “Enter”, bus galima išsiųsti atsakymą. Paspaudus “X” mygtuką atsakymo žinutė bus atšaukiama.

* Redaguoti savo jau išsiųstą žinutę
![image](https://github.com/user-attachments/assets/67a139a6-68db-49a1-8dcb-f7ecb05f814b)

Norimai pakoregavus žinutę, reikia paspausti “Save”. Tuo atveju žinutė bus koreguota ir prie tos žinutės atsiras indikatorius, kad žinutė buvo koreguota. (orginali žinutė taps nebepasiekiama).	

* Ištrinti savo žinutę
* Pažiūrėti žinutės siuntėjo viešą profilį - Jeigu tai pačio vartotojo profilis, tai mygtukas nusiunčia į privatų profilį

Profilių tipai yra du: viešasis ir privatus. Privatų savo profilį kiekvienas vartotojas prisijungęs gali pasiekti paspaudęs “Profile” mygtuką viršuje.
![image](https://github.com/user-attachments/assets/3d28a053-cb6c-49ea-a204-c14b2f3dd498)
Privačiame profilyje galima matyti pagrindinę informaciją apie save, ją keisti bei ištrinti visą paskyrą.

Viešasis profilis yra pasiekiamas:
* paspaudus ant kito vartotojo žinutės jei tai bendras pokalbių kambarys ir pasirinkus “View profile” mygtuką
* Pažiūrėjus į tuo metu prisijungusių vartotojų sąrašą ir paspaudus ant norimo vartotojo
* Privačiuose pokalbiuose paspaudus ant gavėjo vartotojo vardo pokalbio viršuje
![image](https://github.com/user-attachments/assets/dfb0eeb1-b827-459c-a5d0-5aba7cdae9c0)
Norint parašyti ne viešą, o privačią žinutę, galima paspausti dešiniajame apatiniame kampe esančią ikoną. Ten bus matomi visi aktyvūs pokalbiai su kitais vartotojais. Jei pokalbių nėra, Galima paspausti “New message”, ir, po pirmos išsiųstos žinutės tam vartotojui, bus sukurtas naujas pokalbis pokalbių sąraše. 

![image](https://github.com/user-attachments/assets/3e01c28c-becc-496c-b82b-cc1839dd95c0) 
![image](https://github.com/user-attachments/assets/b7f281c7-bea9-4543-b162-5cd82970aae7)

Kiekvienas forumo narys turi priskirtą jam rolę. Jei tai vienas iš administratorių, vartotojui automatiškai priskiriama “admin” rolė kaip aukščiausia ir kitokia nebus rodoma.
Jei vartotojas yra naujai užsiregistravęs ir dar neišsiuntė nei vienos žinutės, jo rolė bus “Newcomer”. Jei išsiunčia savo pirmąją žinutę - rolė patampa “Member”. Po mažiausiai 10 išsiųstų žinučių, rolė patampa “regular”. Jei paskyra buvo sukurta prieš mažiausiai 30 dienų, rolė patampa “Senior”. Šios rolės hierarchiškai didėja, todėl visada bus rodoma hierarchiškai aukščiausia turima rolė.

![image](https://github.com/user-attachments/assets/df61d6be-38bb-4911-b967-7ef09f66cd98)



