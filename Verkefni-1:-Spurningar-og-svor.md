1.1) 
Supermarket: Is item in the current isle? If yes, take item and leave, if not, head to the next isle
Fibonacci numbers: start with a pair of 1's, combine last two numbers to make a new number, new number is now the latest number, add the latest number and the last number to form a new number, repeat

1.2) 
Shortest path: Start with the point that's in a corner, measure the 3 nearest points, and move for the one with the shortest distance to it, measure again, repeat until finished

1.3) 
a) Stable mynstur eru þau mynstur sem breytast ekki þar sem er ekki pláss til að breytast, t.d, 4x4 kassi getur ekki drepið neina kassa og því er ekki pláss að bæta við mynstrið

b) T.d má nefna 3x1 eða 1x3 turn, hann skiptir á milli að vera 1x3 og 3x1, liggjandi eða standandi. Kassinn í miðjunni breytist aldrei vegna þess að hann er alltaf með 2 kassa lifandi við
hliðiná sér og kassarnir sem eru á hliðinum eru alltaf í sífellum ferli að deyja og að lifna við, svo það kemur alltaf að því að sama mynstur verður til.

c) Flyers eru einfaldlega form sem endurtaka sig og hreyfast eftir ákveðin feril, og má nefna glider sem eitt frægasta tilvik af svona mynstri

1.4) a) Sambandið á milli Decision Tree og log2 er fremur einfalt í eðli sínu, með log2 aðferðinni er hægt að reikna út hversu mörgu sinnum þú þarft að gera eitthvað á decision tree til að komast að réttri niðurstöðu samhvæmt vilja notanda
     b) Morse kóði er samsettur úr tveimur einföldum hlutum, dot og dash og decision tree myndast þar sem þessir tveir hlutir eru notaðir í mismundandi samsettum aðferðum að tákna ákveðin letur. Maður getur t.d farið niður eina grein til að segja a, og svo haldið áfram nokkur þrep til að segja allt annan staf, það fer allt eftir hvernig þú setur saman morse kóðan

1.5)
Ályktunin sem ég dró af þessu er að, einfaldlega sagt, er ekki hægt að lækka stærðina á bitmaskinu án þess að minnka gæðin á myndinni. Er hægt að lækka bitmaskið svo það lýti ágætlega út, en það er mjög erfitt að vinna með það svo að þú fórnar engum litagæðum þar af leiðandi. Það sem maður þarf svolítið að meta sjálfur er, hvaða litum er hægt að fórna svo myndin lítur samt vel út og er ekki of stór út frá því

1.6) 
	Sauðakóði: Kanna hversu mörg horn eru, margfalda 180 * (fjölda horna-2), deila útkomuna með fjölda horna, Gráður fyrir öll horn kominn og geymd, teikna línu milli tveggja horna, snúa (180-gráður stærð horna) til hægri, endurtaka 5 og 6 með fjölda horna. 

	Kóðalausn: 
	    def draw(angles)
	    	gradur = 180 * (angles -2)
	  	e = degrees/angels
		for x in range(angles)
		    fd 100
		    rt (180 - e)
		
1.7) 
a) Alan Turing var breskur Stærðfræðingur sem fann up hugmyndina fyrir "Turing vél"ina, sem er ímynduð vél sem reiknar út algorythma út frá löngum strengjum af 0 og 1. Byrjar maður alltaf með eitt par af 0 og 1 og samhvæmt áhveðnum reglum er strengurinn breyttur og lengdur eftir þörfum

b) Vélrænt nám er einfaldlega sagt ferlið sem ákveðin forrit fara í gegnum þar sem þau taka við input frá notendum og læra ákveðna hluti útfrá því svo forritið getur breytt hvernig það virkar og hvernig það ákveður hvað á að gefa notenda. 	

c) Hermun er það sem er kallað að eftirherma reglur heimsins eins og við þekkjum hann til að kanna ákveðnum niðurstöðum í vefrænu umhverfi

1.8) 

1. Taka inn tölu
2. Reikna hversu löng talan er
3. Reikna X0 þar sem X0 = lengdTölu * 10^2
4. Reikna Xn þar til Xn = Xn-1 með jöfnunni    Xn = 1/2 * (Xn-1 + S/Xn-1)


1.9)
Pseudocode
1. Færa disk a-1 frá A til B
2. Færa disk a-2 frá A til C
3. Færa disk a-1 frá B til C
4. Endurtaka