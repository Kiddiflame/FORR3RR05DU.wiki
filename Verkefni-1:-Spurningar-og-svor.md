1.1) 
Supermarket: Is item in the current isle? If yes, take item and leave, if not, head to the next isle
Fibonacci numbers: start with a pair of 1's, combine last two numbers to make a new number, new number is now the latest number, add the latest number and the last number to form a new number, repeat

1.2) 
Shortest path: Start with the point that's in a corner, measure the 3 nearest points, and move for the one with the shortest distance to it, measure again, repeat until finished

1.3)

1.4) a) Sambandið á milli Decision Tree og log2 er fremur einfalt í eðli sínu, með log2 aðferðinni er hægt að reikna út hversu mörgu sinnum þú þarft að gera eitthvað á decision tree til að komast að réttri niðurstöðu samhvæmt vilja notanda
     b) Morse kóði er samsettur úr tveimur einföldum hlutum, dot og dash og decision tree myndast þar sem þessir tveir hlutir eru notaðir í mismundandi samsettum aðferðum að tákna ákveðin letur. Maður getur t.d farið niður eina grein til að segja a, og svo haldið áfram nokkur þrep til að segja allt annan staf, það fer allt eftir hvernig þú setur saman morse kóðan

1.5)
Ályktunin sem ég dró af þessu er að, einfaldlega sagt, er ekki hægt að lækka stærðina á bitmaskinu án þess að minnka gæðin á myndinni. Er hægt að lækka bitmaskið svo það lýti ágætlega út, en það er mjög erfitt að vinna með það svo að þú fórnar engum litagæðum þar af leiðandi. Það sem maður þarf svolítið að meta sjálfur er, hvaða litum er hægt að fórna svo myndin lítur samt vel út og er ekki of stór út frá því

1.6) 
	Sauðakóði: 
	    1. Kanna hversu mörg horn eru
	    2. 180 * (fjölda horna-2)
	    3. deila útkomuna með fjölda horna
	    4. Gráður fyrir öll horn kominn og geymd
	    5. teikna línu milli tveggja horna
	    6. snúa (180-gráður stærð horna) til hægri 
	    7. endurtaka 5 og 6 með fjölda horna. 

	Kóðalausn: 
	    def draw(angles)
	    	gradur = 180 * (angles -2)
	  	e = degrees/angels
		for x in range(angles)
		    fd 100
		    rt (180 - e)
		
