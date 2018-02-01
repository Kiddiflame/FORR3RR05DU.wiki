1)
Ubuntu er stýrikerfi í Linux fjölskyldunni sem er byggt út frá Debian kerfinu. Ubuntu er m.a notað í PC tölvur og vefþjónar nýta sér Ubuntu líka og er Ubuntu vinsælasta kerfið fyrir svo kallað "cloud computing" og er jafnframt vinsælasta linux kerfið. Linux í grunnin sinn er open source, þannig að er hægt að hanna útfrá linux kerfinu, og er Ubuntu eitt slíkt dæmi, þó það kemur lítið á óvart.

2)
Apache og Nginx eru mjög svipuð að mörgu leiti og eru notuð víða á netinu

Apache
Robert McCool gerði Apache í 1995, og var það þróaf af Apache Software Foundation frá árinu 1999 allt til nú. Apache hefur lengi verið vinsælasti vefþjónninn en nýlega er Nginx og Microsoft ISS að njóta mikillrar vinsældir líka. Apache vefþjónninn sjálfur er kraftmikill, er hann sveigjanlegur og getur gegnað ýmsum hlutverkum og er studdur af mörgum vöfrum vegna vinsældarinnar

Nginx
Nginx var hannað árið 2002 af Igor Sysoev og var það sérgert til að bæta um takmarkanir sem Apache hafði sem vefþjónn og var sett sérstaka áherslu í að þjónninn sé léttur og auðveldur í keyrslu og víkkað þjónustu hæfileika kerfisins, svo eldri tölvur gætu nýtt Nginx líka. Nginx er líka jafnframt gott í að hosta static síður og að gefa dynamic skipanir í forritin sem keyrast í þeim vefsíðum

3)

a. Common Gateway Interface (CGI)
Common Gateway Interface býður upp á samskiptareglur fyrir ýmsa vefþjóna svo maður getur unnið með ýmis forrit remotely og hægt er að vinna með html kóðan á gefnum vefsíðum.  

b. mod_python
mod_python er module sem er notaður til að gera vefþjón compatible með python forritunarmálið, og er mod_python ætlað í notkun við HTTP server-a

c. FastCgi og SCGI
FastCGI og SCGI eru báðir modules fyrir HTTP byggðir útfrá CGI, FastCGI leggur meiri áherslu á hraða og að gera vefsíður kleyfar í að taka við fleiri beiðnum í einu. SCGI er byggt til að vera svipað og CGI í virkni en er einfaldar og léttar til að nýta sér. 

d. mod_wsgi
Mod_wsgi er önnur Apache HTTP server module og styður við python 2.6 og python 3.2, það er annað val á móti mod_python, CGI og FastCgi og er svipað í virkni

e. Gunicorn
Gunicorn er Python WSGI HTTP þjón byggt á unicorn verkefni RUBY fyrirtækisins  og er samhæft við marga vefra, m.a Django

f. uWSGI
Forrit fyrir hýsinga þjónustur, cherokee og NGINX þjónar eru skiptir niður svo hægt sé að vinna betur með uWSGI

4)
Ubuntu er Stýrikerfið og er vinsælasti stýrikerfið í Linux fjölskyldunni fyrir vefþjóna, vefþjónnin er geymd einhverstaðar sem vonandi hefur netsamband og application hefur forritin eins og python og html. Stýrikerfið setur allt í gang eins og vefþjónin og stjórnar auðlindirnar sem hvert forrit fær að nota, vefþjónnin kemur skilaboðinn/vefsíðum til skila og application hefur forritin. https://qph.ec.quoracdn.net/main-qimg-1718f67b27fbda7119d7bac5ccef91df

5)
PIP tekur við, packar og flytur hugbúnað sem er byggt í python tungumálinu. "pip" stendur fyrir Pip installs packages eða Pip installs python

6)
Er voða erfitt að svara þessarri spurningu en  meðal munanna milli HTTP 1.1 og 2.0 er hraðinn á virkninni, hversu fljótlega beiðnir eru sendar til serverins og svör til baka til kúnna, og fleirra.

7)
Secure Shell(SSH) er ákveðið öryggis atriði í vefrum sem dulritar beiðnir milli notenda og server-a svo hægt er að hafa örrugt samband á óöruggu nettengingu

8)
two-factor authentication (2FA), er öryggisaðferð sem er sérgerð til að vera meðal öruggustu aðferum sem til eru á markaðnum eins og er. þarf ýmis gögn sem aðeins notandi sem á réttinn hefur ákveðin aðgang að, t.d bankanúmer, eða í fáum tilvikum, er hægt að fá fingrafara skanna

kostir:
2FA er fáranlega örrugt system og er það almennt notað í professional heimnum

gallar:
Aðal gallinn sem fylgir 2FA er að það er þungt kerfi og er talsvert hægara en aðrir möguleikar fyrir öryggiskerfi 

9)
IPv6 er nýjasta útgáfan af Internet Protocol(IP) og er notað í svipuðum tilgang og IPv4, til að breyða út ip tölum til notenda sem tengjast ákveðnum networkum og var gert til að koma í veg fyrir þann veikleika sem IPv4 hefur, það er, að að einhverjum punkti verður ekki hægt að búa til nýjar IP tölur, og er IPv6 ætlað til að vera nýtt í staðinn fyrir IPv4

10)
Lenti í smá veseni með SSH key og var hakkað inn í server minn, þarf að byrja aftur :( Reyni að hafa það til aftur þegar ég get