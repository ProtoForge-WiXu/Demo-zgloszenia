# Demo — Zgłoszenia awarii

Przykładowy, osobny formularz zgłoszeń awarii (ProtoForge). Dane firmy to placeholdery
("Twoja Firma Sp. z o.o." itd.) — podmień je przy generowaniu realnej wersji dla klienta.

Formularz wysyła dane do tego samego GAS co apka demo (`Demo-apka-`), pod warunkiem że
backend ma wdrożony `gas/Code.js` z tamtego repo (obsługuje `verifyKodObiektu` i
`action: "newZgloszenie"`).
