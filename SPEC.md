# ProgrammingClub

Aplicație pentru un club de programare: membrii se înscriu, plătesc
abonamentul lunar și citesc anunțurile clubului.

## Entități
- **Member**: nume, email, data înscrierii
- **Subscription**: membrul, luna (an și lună), suma, plătit (da/nu)
- **Announcement**: titlu, text, data publicării, autorul (un membru)

## Relații
- Un membru are mai multe abonamente, câte unul pe lună.
  Un abonament e al unui singur membru.
- Un membru poate scrie mai multe anunțuri. Un anunț are un singur autor.

## Reguli
- Id-urile și data publicării le stabilește serverul, nu clientul.
- Emailul e unic: doi membri nu pot avea același email.
- Un membru are cel mult un abonament pe lună.
- Suma unui abonament e mai mare decât 0.
- Titlul unui anunț e obligatoriu și are cel mult 100 de caractere.
- Doar adminul publică anunțuri. Un anunț îl poate șterge doar autorul
  lui sau un admin (de implementat la securitate).

## Ce se poate face (prin API, de la Laboratorul 3)
- anunțuri: lista, un anunț, publicare, ștergere
- membri: lista, un membru, înscriere
- abonamente: abonamentele unui membru, marcarea unui abonament ca plătit

## Nu facem (deocamdată)
- plăți online: „plătit” îl bifează adminul
- notificări pe email