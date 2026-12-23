# Milestone 2

## Izrada lijana

Unutar "for" petlje, za svaki kat dodane su lijane koje vise s krova. Unutar subnet čvora najprije je napravljen čvor "box" koji je visine jednog kata, uključujući visinu krova, a širina i dubina odgovaraju širini i dubini krova. Ovaj se kvadar može zatim provući kroz čvorove "VDB from polygons" i "convert VDB" za bolji prikaz kvadra, no može se i ostaviti bez prilagodbe (implementirano s čvorom "switch"). Na kraju se kvadar rastavi na manje djelove s čvorom "remesh", a veličina djelova se može kontrolirati parametrom "vinesTargetSize".

Lijane su implementirane pomoću čvora "find shortest path" koji traži najkraći put između početnih i krajnjih točaka. Za početne točke nasumično su odabrane točke s gornje plohe kocke (dobiveno s čvorom "mask by feature"). 

Za krajnje točke se s čvorom "mask by feature" i "group by expression" odabrala jedna strana, koja će kasnije služiti kao temelj. Zatim se iskoristio čvor "distance along geometry" kako bi se izračunala udaljenost od gornje plohe, a s čvorom "attribute remap" se udaljenost se s intervala [min, max] prilagodila na interval [1, 0]. Iz svih točaka s jedne strane plohe se s čvorom "group by expression" odabrao broj točaka određenih parametrom "endVines", a njihov odabir je ovisio o prethodno izvedenoj udaljenosti.
![](images/image-1.png)
![](images/image-2.png)

S groupom početnih i krajnjih točaka odabranima, koristili su čvorovi "find shortest path" (s postavkom "any start to each end"), "attribute adjust color" i "resample" kako bi se dobile krivulje za lijane. Te su krivulje bile temelj za dvije stvari.

Krivuljama je pomoću čvora "sweep" dan 3D oblik, a radijus je određen nasumičnim brojem između parametara "minVineRadius" i "maxVineRadius", a one su zatim obojane pomoću čvora "attribute adjust color".

Drugo za što su se koristile temeljne krivulje je izrada lišća na lijanama. Čvorom "distance along curve" se izračunala udaljenost po lijanama te se zatim s "attribute remap" ta udaljenost prilagodila na interval [1, 0]. Iz krivulje su se izvukle samo točke s čvorom "add" i kvačicom na opciji "delete geometry but keep the points". Tim točkama je zatim pridjeljen šum koji se koristio u "attribute wrangle" čvoru za određivanje veličine lista u svakoj točki (`p@scale = dist * noise;`). Točkama su pridjeljene normale preko čvora "attribute transfer", a one su izračunate iz 3D modela lijana (dobivenih iz čvora "sweep") kojima je promjenjena geometrija s čvorom "remesh grid". Na normale se zatim primjeni "attribute randomize" kako bi se listovi okrenuli u različite smjerove.
![](images/image-3.png)
Točkama su također dane različite boje s čvorom "attribute adjust color". Na kraju su dobivene točke spojene na desni ulaz čvora "copy to points" gdje proslijeđuju informacije gdje se slike lišća trebaju pojaviti. Slika lista se učitava pomoću čvora "gltf" nakon kojeg se količina geometrije smanjuje s čvorom "poly reduce", a izlaz se spoji na desni ulaz čvora "copy to points". 

S "attribute create" stvorimo atribut "path" kako bi se kasnije mogla tekstura povezati u Solarisu. Na kraju se izlaz spoji s 3D modelom krivulja kako bi se dobile lijane. Rezultat se spoji na "attribute wrangle" koji odlučuje hoće li se lijane prikazati ili ne s obzirom na to postoji li na toj strani prozor. 
![](images/image-4.png)

Ovo se ponovi za svaku stranu kata.


## Izrada teglice biljaka uz prozore

Kvadar, odnosno čvor "box", je služio kao temelj za izradu teglica za biljke. Njegovi se rubovi ukose (engl. *bevel*) s čvorom "poly bevel", a zatim mu se boja zadala s "attribute adjust color".

Temeljni kvadar je također služio i kao početak za izradu lišća i cvijeća u tegli. Broj poligona se poveća s čvorom "remesh grid" kako bi se dobilo više točaka, a on se zatim spoji na dva čvora, čvor "normals" (koji će trebati kasnije) i čvor "group". Kao početna grupa se uzmu sve točke kojima je normala u smjeru y = 1. S čvorom "distance along geometry" se od početnih točaka izračuna udaljenost, koja se s "attribute remap" prilagodi na interval [0, 1]. Nakon toga, kreira se novi atribut "noise" s čvorom "attribute noise" koji se, uz udaljenost, koristi u čvoru "attribute wrangle" kako bi se odredila veličina svakog lista, odnosno cvijeta, u nekoj točki (`p@scale = dist * noise;`)
![](images/image-5.png)

S čvorom "scatter" se nasumično odrede točke u kojima će se prikazivati lišće, odnosno cvijeće, s time da se koristi različita varijabla "seed". Točkama se s "attribute transfer" pridjele prethodno dobivene normale iz čvora "normals" koje se zatim prilagode s "attribute randomize" kako ne bi svo lišće, odnosno cvijeće, bilo okrenuto na istu stranu. Ove točke služe kao desni ulaz na čvor "copy to points". Za lijevi ulaz iskoristimo čvor "gltf" koji koristi zapis slike `.gltf` te tako učitamo sliku i teksturu lišća i cvijeća. Učitanom objektu smanjimo geometriju s "poly reduce", pa je tek onda spojimo na ulaz čvora "copy to points".
![](images/image-6.png)

S dva "attribute create" stvorimo atribut "path", jedan za lišće te drugi za cvijeće, kako bi se kasnije mogle teksture povezati u Solarisu. Njihove izlaze spojimo s prilagođenim kvadrom s početka čvorom "merge" kako bi se dobila tegla za cvijeće. Na kraju se izlaz spoji na "attribute wrangle" koji odlučuje hoće li se tegla prikazati ili ne s obzirom na to postoji li na toj strani prozor. 
![](images/image-7.png)

Ovo se ponovi za svaku stranu kata.


## Prilagodba boja i osvjetljenja zgrade

Trenutna zgrada je prikazana jednobojno, s bojom određenom parametrom. S čvorom "attribute noise" dodaje se boji vrijednost šuma između parametara "minNoiseCd" i "maxNoiseCd".

Uz to, za metalne ploče su dodani parametri "plateSpec" i "plateMetal" kojima se može zadati vrijednost varijabli "specular" i "metalness" za ploče. Te se varijable koriste u Solarisu za postavljanje spekularne i metalne komponente za ploče.

Slično kao kod ploča, za prozore se dodala varijabla "specular" koja se može prilagođavati parametrom "windowSpec".

Nakon što se spoji kat i prije nego što se dodaju lijane i teglice biljaka, izradi se čvor "attribute create". Kreira se atribut "path" koji će služiti u Solarisu kako bi se dobro priakzali spekularni i metalni elementi zgrade.


## Spajanje materjala u Solarisu

Unutar "stage" network se uveze zgrada pomoću čvora "sop import". Nakon toga se zgrada spoji na čvor "material library" u kojem se izgradi 3 materijala, jedan za zgradu, drugi za lišće, a treći za cvijeće. Unutar čvora se postavi "materialx builder" za svaki materjal.

Unutar izgraditelja materjala za zgradu, izradimo tri čvora "mtlx geometry property value". U prvom postavimo strukturu podataka na "color" i nazovemo je "displayColor" što predstavlja samu boju objekta te je spojimo na "mtlx standard surface" pod "base_color". Za drugi postavimo strukturu podataka na "float" i nazovemo je "metalness" te njezin izlaz spojimo na "mtlx standard surface" pod "metalness". Za zadnji čvor također stavimo strukturu podataka na "float", a nazovemo ju "specular". Njezin izlaz postavimo na ulaz "mtlx standard surface" pod "specular". Vrijednosti "metalness" i "specular" će se postaviti na prije zadane vrijednosti parametrima samo na ploče i prozore, a na mjestima koja nisu priej definira se postavlja nula.

Izgraditelji materjala za lišće i cvjeća su skoro identični, a jedina im je razlika slika koju učitavaju. Unutar njihovog izgraditelja materjala postavlja se čvor "mtlx image" koja omogućava učitavanje teksture. Izlaz tog čvora prvo pomnožimo s bojom određenom točkama u kojima se nalaze (kako bi se dobio zanimljiviji prikaz), a to se ostvari pomoću čvorova "mtlx geometry property value" i "multiply". Produkt spojimo na "base_color" čvora "mtlx standard surface". 

Nakon čvora "material library" dodamo čvor "assign material". U tom čvoru postavimo tri materjala. Za prvi materjal iskoristimo primitive za zgradu (definirano s varijablom "path") i postavimo materjal za zgradu napravljenu unutar čvora "material library". Isto tako postavimo i za cvijeće i za lišće.
![](images/image-8.png)