Þorsteinn Ingi Karlsson

Vefslóð http://46.101.124.225/lokaverk

Verkefnalýsing 

verkefnið felst í því að maður fer á index síðu sem býður upp á að panta mat á langbest.
viðskiptavinur pantar velur mat sem fer í gagnagrunn (cart) og getur hann séð upphæðinna. 
þegar hann er búinn að velja getur hann valið cart og skoðað það sem valdi og delete hluti sem hann vill ekki.

Json var svaka mikið vesenn og það kostaði dýrmætan tíma að leysa. vandinn var að skrifa inn en vandinn lá í því að það var að overwrite í gangi og þega það var lagað var hann að skrifa vitlaust. 
Ég fékk ábendingu að nota array í staðinn sem virkaði.
en ekki eins og ég vildi, vegna þess að það var alltaf að setja nýtt array yfir gamla arrayið þegar add við cart var gert.
til að forðast það lét ég alltaf lesa úr array yfir í nýtt og gerði foreach á arrayið og lét lesa í nýtt með array push key og svo nýja sem ég valdi líka með array push skipun.

Þetta var einstaklings verkefni.

Það sem hefði mátt gera betur var að hafa notað database eða session og hafa klarað/byrjað á user account, svo mætti setja mynd við hæfi fyrir hverja pöntun 
en allt of mikill af tíma mínum fór í json útfærsluna





