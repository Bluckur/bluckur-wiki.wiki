# Architecture

![Shop Architecture](https://raw.githubusercontent.com/Bluckur/bluckur-wiki/master/Shop/Shop%20Architecture.png)

# Domain

![Domain Model](https://raw.githubusercontent.com/Bluckur/bluckur-wiki/master/Shop/domeinmodel-shop.png)

# ERD

![ERD](https://raw.githubusercontent.com/Bluckur/bluckur-wiki/master/Shop/erd-shop.png)

# Flow

Hieronder worden de verschillende flows beschreven die gerealiseerd moeten worden binnen de shop functionaliteit

## A: Medewerker bezoekt shop (mobile app) en doet een aankoop

1. Medewerker bezoekt shop
2. Medewerker selecteerd producten en gaat naar 'afrekenen'
3. Shop vraagt om de volgende gegevens:
* Bezorggegevens (bv. adres of emailadres)
* Public key medewerker (wordt gehashed opgeslagen)
4. Shop genereerd betaalverzoek (purchase) voor medewerker & slaat deze op in lokale database
5. Shop past balance aan van medewerker o.b.v. public key hash

## B: Shop verwerkt transacties

1. Shop leest laatst toegevoegde block uit & checkt voor transacties naar de shop public key
2. Shop haalt vroegst toegevoegde purchase o.b.v. public key hash op uit database
3. Shop checkt balans van medewerker
4. Wanneer balans genoeg is om purchase te af te ronden wordt deze verwerkt
5. Medewerker krijgt product toegestuurd o.b.c. bezorggegevens

## C: Admin functionaliteit 1

_TODO_