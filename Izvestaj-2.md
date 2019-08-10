# Dodat rad sa tastaturom:
	-pokrece(g i G) i zaustavlja(p i P) animaciju.
	-krece se na strelice:
		-levo, desno na strelice
		-ka gore skok.
		-ka dole ubrzava pad pri skoku.

Promenjen polozaj kamere i podloge tako da je sad napred pozitivan deo z ose(U prosloj verziji
napred je bio negativan deo z ose) zbog lakseg i prirodnijeg racunanja.

Cisto postavljene neke prepreke radi osecaja pri kretunju napred.

Dodata rotacija kuglice.

Vracam kuglicu i kameru na prvu polovinu puta kada predje na drugu polovinu puta.

# Problemi:
	-Prilikom drzanja tastera za skretanje ne skrece odmah nego tek posle nekog vremena.
	-Prilikom drzanja tastera za skretanje i pritiska skoka prestaje da skrece kuglica iako jos
		uvek drzim taster za skretanje.
	Ova dva problema cu pri kraju resavati kad mi sve drugo proradi.
	-kad se kuglica i kamera vracaju u nazad opet vidim pocetak staze
	to je lako resiti ali ostavicu namerno ovako da znam kad se vraca.

# plan:
	Napraviti prepreke i kad kuglica dodje do druge polovine onda prepreke iz druge
	polovine pomeriti kao i kuglicu i kameru na prvu polovinu i zatim opet napraviti 
	nove prepreke na drugoj polovini.
	Odnosno potpuno promeniti datoteku prepreke.c koja je ovde sluzila samo kao osecaj kretanja.
![Slika 2](https://github.com/MATF-RG18/RG122-igrica-moj-subway-surfers/blob/master/slike_izvestaja/slikaZaIzvestaj2.png)
