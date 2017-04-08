# Typography

## Main font & färg
`Roboto #FFFFFF eller white`

## Secondary font & färg
`Roboto #212121`

# Färg

## Main färg
`#FFFFFF eller white`

## Secondary färg
#F44336 , #2196F3 , #009688 , #4CAF50 , #FFC107 , #607D8B

# Komponenter

## Header
Header ska var den översta komponenten på sidan och innehålla LOGO, eventuell sökbar och en eventuell kundvagn, samt navigeringsfältet.

Alla komponenter skall gruppas ihop till header content som ska ha en bredd på 65vw och ha en left + right padding på 16px.

Navigeringsfältet skall också ha ett navigerings content som ska ha en bredd på 70vw och en left + right padding på 16px.

### Header egenskaper:
`Width: 100vw`   
`Height: 156px + (52px, navigeringsfältet)`   
`Align-content: center`  
`Flex-direction: column`  
`Färg: #FFFFFF eller white`  
`Skugga: 4px 6px #000 opacity: 0.2`

### Header content egenskaper:
`Width: 70vw / Max-width: 1300px`    
`Height: 156px`  
`Flex-direction: row`  
`Padding: 0 16px 0 16px`  
`Justify-content: space-between`

### Navigeringsfältet
`Width: 100vw`   
`Height: 52px`  
`Justify-content: center`  
`Align-items: center`  
`Färg: Secondary`

### Navigerings content
`Width: 70vw / Max-width: 1300px`  
`Height: 52px`  
`Justify-content: flex-start`  
`Align-items: center`  
`Flex-direction: row`  
`Padding: 0px 16px 0px 16px`

### Navigeringsflikar 
`Width: 100px`  
`Height: 52px`  
`Färg: Secondary`  
`Text färg: #FFFFFF eller white`  
`Justify-content: center`  
`Align-content: center`  
`(Hover: Backgrounds-color: #FFFFFF eller white, opacity: 0.2 (Transition: 0.1s)`  
`Text storlek: 15px`  
`Text Färg: #FFFFFF eller white`

### Navigeringskategorier  
`Flex-wrap: wrap`  

### LOGO
`Bild: Max-width: 150px / Max-height: 52px`    
(Bild måste vara simpel och inga överdrivna detaljer. Helst namnet på företaget för att göra det tydligt för användaren.)    `Text: Font storlek: 30px, text färg: #212121`

## Sökfält
Sökfältet är ett fält som innehåller inputfält & en sökknapp. Söknappen ska vara längst till höger.

### Sökfält Egenskaper
`Width: 600px`   
`Height: 36px`  
`Border: 1px solid #212121`  
`Justify-content: space-between`  
`Padding: 2px`

### Inputfält
`Type: search`   
`Width: 600px - (40px + 2px)`   
`Height: 52px`   
`Text: 20px #212121`  
`Border: none`

### Sökknapp
`Width: 40px`   
`Height: 36px`  
`Justify-content: center`   
`Align-content: center`    
`Färg: Secondary` 
`Border: none`   
`Icon: 24px`  

## Display knappar
Display knappar är till för de knappar som är lite större och ska synas mer som exempelvis "Kundvagn".
`Width: 200px`  
`Height: 52px`  
`Färg: #FFFFFF eller white`  
`Skugga: 4px 6px #000 opacity: 0.2`  
`Justify-content: center`  
`Align-content: center`  
`Icon: 24px`

## Knappar
`Width: 100px`  
`Height: 36px`  
`Padding: 0 16px 0 16px`  
`Justify-content: center`  
`Align-content: center`  
`Färg: Secondary`  
`Text: 15px #FFFFFF`  
`Skugga: 4px 6px #000 opacity: 0.2`

# Huvud container

## Huvud container
Detta är containern som innehåller allt på sidan och är "barn" till body.  
`Width: 100vw`  
`Flex-direction: column`  
`Align-items: center`

## Huvud content
`Width: 70vw / Max-width: 1300px`  
`Padding: 16px`  
`Flex-direction: column`  
`Färg: #FFFFFF`   
`Skugga: 4px 6px #000 opacity: 0.2`

## Media
Media är den delen som visas överst i huvud content och är en "slideshow" med viktiga nyheter eller erbjudanden.
Width: 70vw / Max-width: 1300px
Height: 300px

## Nyheter & Tips
Detta är till för att visa alla andra nyheter eller tips till kunderna och ska visas som block i olika höjder men samma bredd. De ska även "fadea" in när man scrollar till de. Detta ska finnas under median.

## Nyhets block
`Skugga: 4px 6px #000 opacity: 0.2`  

## Produktblock
`Width: 70vw`  
`Max-width: 1300px`  
`Height: 208px`  

# Kundvagn  

## Kundvagnlabels  
Artiklar: `flex-grow: 3`  
Töm kundvagn & Spara kundvagn: `flex-grow: 1` 

## Betalning inputs  
`Width: 300px`  
Postnummer & Mobilnummer: `width: 140px`

# Footer  
`Width: 100vw`  
`Height: 400px`  
`Flex-direction: column`  
`Justify-content: center`  
`Align-items center`  

# MOBIL  

Allt: `flex-direction: column`  
Main-content: `Width: 100vw`  
News: Visa färre och ej viktiga nyheter  
Navigeringsfält: Gör om till en meny  
Kundvagn: Visa bara en kundvagnsikon
