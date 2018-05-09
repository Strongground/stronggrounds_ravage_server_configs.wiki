[GEORGE FLOROS hat paar schöne skripte gesammelt](https://forums.bohemia.net/forums/topic/215850-compilation-list-of-my-gf-scripts/)

["LIFE" Framework - noch nicht getestet](https://forums.bohemia.net/forums/topic/190439-mp-rpframework-modular-roleplaying-framework-for-arma-3/)

[INCON Skriptsammlung - INDBI-gestützt: ](https://forums.bohemia.net/forums/topic/198348-release-incon-scripts-a3/?tab=comments#comment-3120775)

Hier eine Idee, wie man die BIS-Ziegen und Schafe oder auch die Kühe aus der WarfareThai Mod sinnvoll nutzen könnte: 

1) Manuell eine Herde platzieren und allen Tieren einen Variablennamen geben

2) Einen Trigger irgendwo auf der Map platzieren mit folgendem Aufbau:

`condition: player distance2D kuh_1 <= 5;
onActivation:player addItemToUniform "herl_dri_milk";`

3)MUUUH!!! Da kommt wieder der Melker mit den kalten Händen! xD

Ist natürlich noch verbesserungswürdig; leider konnte ich mit isKindof + classname der Kühe den code nicht auslösen. Hast du ne Idee, wie man solche Ambient Animals abfragt?



