# Planungen für 1.0

Dies ist eine unverbindliche Liste von Dingen, die mit dem nächsten Release kommen könnten:
* Entsorgung einer Reihe von Klassen, die "deprecated" sind
* Interne Umstellung der Verwaltung der einzelnen Felder: die interne Hashmap (String -> Feld) wird auf Hashmap (Enum -> Feld) umgestellt werden. Momentan findet hier noch zuviel "Magic" durch die Verwendung eines Strings als Schlüssel statt.