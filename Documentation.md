# Dokumentation
### - V5
#### - Vad du har gjort idag
Skrivit upp en del idéer om hur jag skall lösa vissa saker databasmässigt, i synnerhet hur jag skall hantera bilder.
Börjat arbeta och bygga databasen i DB browser. Slutligen skrev jag också upp en ordning för vilka moment/delar av sidan jag skall bygga
först och hur byggandet kommer se ut, så en planering typ.
#### - Vad som gick bra idag
Att jag fått mer tydlighet i hur jag skall lägga upp arbetet men också hur jag löser
flera tekniska problem.
#### - Vad som gick mindre bra/dåligt idag
Jag hann inte komma särskilt långt på databasen
#### - Vad du skall göra för att förbättra det som gick mindre bra
Inte använda lika många fönster och liknande, samt även använda stationär dator istället då det är lättare för mig 
att jobba via den, med flera skärmar och bättre mus osv osv osv.
#### - Vad du skall göra nästa gång
Bygga klart databasen och börja jobba på grundläggande crud-funktionalitet.


### - V6
#### - Vad du har gjort idag
Byggt klart databasen och lärt mig en del om MVC. Jag har även skapat layout.slim och gjort lite mer i mappstrukturen.
#### - Vad som gick bra idag
Att bygga min relationstabell och att fixa till mitt ER-diagram som innehöll en relationstabell för mycket (kardinaliteten krävde inte en relationstabell utan räckte med en främmande nyckel hos en entitet, p.g.a en-till-många relation)
#### - Vad som gick mindre bra/dåligt idag
Saker och ting gick inte så fort för att jag återigen får försöka komma ihåg all syntax som vi lärt oss, det är mycket att komma ihåg och
man får göra lite saker i taget.
#### - Vad du skall göra för att förbättra det som gick mindre bra
Fokusera på en sak specifikt istället för att försöka se helheten i all kod direkt, således att jag inte håller på att förstå allt samtidigt utan särskilt stor framgång istället för att fokusera på en sak i taget.
#### - Vad du skall göra nästa gång
Börja bygga in grundläggande crud-funktionalitet i applikationen.

### - V8
#### - Vad du har gjort idag
Idag har jag arbetat främst en del med databasen men också att få igång förstasidan på hemsidan, skapat några funktioner i model.rb och skapat en fullbordad registreringssida, med en del felhantering och validering.
#### - Vad som gick bra idag
Jag fick bättre koll på hur jag skall arbeta vidare i projektet och hur jag skall gå tillväga (delvis genom en del samtal med lärare där jag skapade mig en bättre bild av hur jag skall göra angående vissa aspekter av applikationen - t.ex. vad skall ingå vart i MVC.)
#### - Vad som gick mindre bra/dåligt idag
Jag hade fortfarande många flikar uppe och hade lite svårt med att komma igång, eftersom det kändes som att jag behövde zooma ut så himla mycket för att få en helhetsförståelse för uppgiften nu när jag inte arbetat med uppgiften på två veckor. Dessutom har det varit svårt att jobba med skoldatorn.
#### - Vad du skall göra för att förbättra det som gick mindre bra
Framförallt byta till stationär dator där jag har fler skärmar och bättre skrivbord samt mus => möjliggör effektivare arbete. Samtidigt skall jag tänka på att kanske göra lite småändringar under veckan (innan nästa lektion) så att jag känner att jag inte tappat bort mig tills nästa lektion, dvs att jag har god koll på min projektplan och struktur mm.
#### - Vad du skall göra nästa gång
Bygga login-sidan och funktionalitet samt börja på lite delsidor som navigerar en till olika subs, och i sin tur börja tänka på/arbeta med strukturen hos olika subs mm.

### - V9
#### - Vad du har gjort idag
Idag har jag arbetat främst med en del förändringar på registreringarbetet och skapat en standardslimfil till meddelanden som kan innehålla olika content beroende på typ av felmeddelande eller annat meddelande - således slipper jag att ha onödigt många slim-filer. Dessutom har jag skapat hela login-funktionaliteten (inkl massa validering och authentication) och inlett "hubben".
#### - Vad som gick bra idag
Jag fick lagt en grund för CRUD-funktionaliteten som nu kommer att vara lättare att bygga då jag har ett användarsystem på plats. Dessutom har jag lyckats få saker att fungera i enlighet med MVC på ett bra sätt.
#### - Vad som gick mindre bra/dåligt idag
Jag hade lite svårigheter med vad som bör hållas i app.rb och vad som bör hållas i model.rb, men i övrigt gick MVC-aspekten ganska bra.
Under genomgången av inner-join förstod jag inte till 100% hur det fungerade men jag tror att när jag väl behövder använda mig av det kommer jag lättare att förstå det då nu när jag fått det introducerat för mig.
#### - Vad du skall göra för att förbättra det som gick mindre bra
Jag skall tänka på att komma igång direkt och inte hålla på med att tänka allt för mycket i början, utan att fortsatt planera i slutet av lektionen istället för början - det tar för mycket tid ibland.
#### - Vad du skall göra nästa gång
Bygga en fungerade hub för alla användare och skapa så att man kan kan se sina subs och kan skapa nya subs mm, Explore-delen tar jag en bit efter att jag fått igång sidan med posts i subs och kommentarer på posts:en. Tanken är att man skapar post i ett eget formulär där man också fyller i till vilken subreddit den skall postas i (och sedan skickas man direkt till subredditen), medan man skapar nya subreddits under "my subs" sidan.

### - V10
#### - Vad du har gjort idag
Jag har börjat bygga grundläggande CRUD funktionalitet och börjat bygga in lite kardinalitet mellan olika entiteter, såsom mellan users och posts. Jag har även fixat till inloggningsystemet och sessions-systemet således att forumet går att åtkomma som gästanvändare. Dessutom har  lagt till en funktionalitet som tillåter inloggade användare att inte behöva logga ut och in om de stänger ner webbsidan och sedan går in på den igen (kort efter).
(I början av lektionen installerade jag alla gems och db browser på min stationära dator vilket tog några minuter också)

#### - Vad som gick bra idag
Det gick bra att använda sessions i applikationen och jag fick saker att flyta på bättre än tidigare, d.v.s att jag inte behöver kolla 
upp "hur gjorde man nu igen" lika ofta, vilket lett till att jag kan arbeta snabbare och effektivare.
#### - Vad som gick mindre bra/dåligt idag
Jag fick lite problem med att vissa funktionsanrop inte ville fungera ibland, men då 
märkte jag att det var små buggar som jag missat fixa eller dylikt åtgärdbart.
#### - Vad du skall göra för att förbättra det som gick mindre bra
Delvis använda byebug samt noggrant läsa igenom de rader där jag får error för att lättare kunna se vart det har gått fel.
#### - Vad du skall göra nästa gång
Jag skall fortsatt bygga explore-sidan och hantera kardinalitet, jobba mycket med databasinteraktion och en del CRUD.

### - V11
#### - Vad du har gjort idag
Byggt vidare på explore-sidan där jag med hjälp av lite annorlunda SQL-anrop och flera egenkodade hjälpfunktioner lyckats skapa
en funktion som kan ta fram en lista med alla subs ordnade efter hur många prenumenanter som de har (vilket framgår i tabellen/enheten subs_users_rel). 
Varje hash i arrayen har varit en sub, och array[0] ger hashen till den sub med flest prenumenranter, och också antalet prenumeranter osv.
Med hjälp av detta har jag kunnat bygga en top 5 list sub och även en "all subs list" till explore sidan.
Dessutom har jag hjälp en klasskamrat under en längre tid och vi löste problem han hade haft i två veckor vilket jag ansåg vara väl spenderad tid. 

#### - Vad som gick bra idag
Att jobba med nya typer av SQL-anrop och förstå mig på dem genom att använd DB-broswers egna "SQL executer". Med hjälp av den kunde 
jag lättare förstå hur jag skulle använda mig av den nyinlärda SQL-syntaxen.

#### - Vad som gick mindre bra/dåligt idag
Det har varit lite svårt att veta om jag bryter mot Restfull routes eller inte, och ibland anser jag att jag strukturerat enligt rest men känner mig ändå lite osäker. Eftersom rest ofta handlar om specifika enheter som mappar i views kan det inte alltid appliceras på andra format där man har ex olika sidor med flera enheter från databasen som uppvisas och interagerar med varandra.

#### - Vad du skall göra för att förbättra det som gick mindre bra
Fråga och diskutera med om Restful routes med lärare.

#### - Vad du skall göra nästa gång
Jag skall fortsatt bygga explore-sidan och hantera kardinalitet, jobba mycket med databasinteraktion och en del CRUD. Tanken är jag först skall
skapa "hottest post" kolumnen i explore sidan, men sedan fortsätta vidare på "my subs" och så vidare.

### - V12
#### - Vad du har gjort idag
Idag har jag börjat på hottest post och även ändrat en del knappar, samt ändrat en del småsaker på applikationen som gett upphov till buggar.

#### - Vad som gick bra idag
Att


#### - Vad som gick mindre bra/dåligt idag
Jag har försökt skapa flexboxes m.h.a css för mina olika divvar på explore sidan (vill inte att allt bara skall komma staplat neråt utan och ha cirka 75% av viewport width blankt/white-space.) Dock har en del buggar uppstått då jag försöker tilldela divvar klasser och texten i divven överlappar nav-baren av någon anledning. Dessutom var det svårt att hitta mycket information om slim och denna bugg.

#### - Vad du skall göra för att förbättra det som gick mindre bra
Prata med Emil och fråga klasskamrater och se ifall samma sak hänt dem eller om det kan vara någon annan bugg, såväl som att försöka hitta mer om det online. Till vidare kan jag fortsatt bygga webbapplikationen utan att bry mig om design och html/css struktur, då jag i ett senare skede kan bygga flexboxar och så vidare, och då det är bättre att fokusera på databasinteraktion och funktionalitet nu.


#### - Vad du skall göra nästa gång
Bygga klart hottest posts sidan och sedan börja bygga på "My subs" samt börja implementera profilbilder och bildhantering.


### - V15
#### - Vad du har gjort idag
Idag har jag skapat min create funktionalitet för posts.

#### - Vad som gick bra idag
Jag fick option-taggen att fungera bra med en .each loop för att printa ut val till användaren för således att hen kan välja vilken subreddit posten skall postas i. 


#### - Vad som gick mindre bra/dåligt idag
När jag arbetade med option-tagen råkade jag missa ett solklart syntax fel då jag försökte få ut värdet på en nyckel i en hash subreddit genom att skriva subreddit[:id] istället för subreddit["id"], som orsakade mycket tid lagd på felsökning innan jag identifierade det uppenbara felet.

#### - Vad du skall göra för att förbättra det som gick mindre bra
Framförallt skall jag tänka på att felsöka mera och kanske använda byebug på någon sätt, eftersom det var på detta vis jag efter tid upptäckte att subreddit[:id] => nil och på så vis kunde komma ihåg att nyckeln inte skall skriva :id utan "id" i detta fall. Alltså är det viktigt att undersöka värdena på allt de man försöker fixa.


#### - Vad du skall göra nästa gång
Nästa gång skall jag bygga klart "hot posts" som jag redan gjort en del på i model.rb, vilket kommer att gå
lättare nu när jag har implementerat ett system för "publish_date", vilket gör att jag kan skapa och använda ett par posts för att testa min hot-posts funktionalitet.



