`Was hab ich gemacht:`

* Loop - Beispiele implementiert
* Beispiele, bei denen versucht wurde mehr mit konkreten Listen zu arbeiten
* lub und glb der Klasse Intervals nachvollzogen (lub und glb sind nicht symmetrisch zueinander)
* Lattice für AList
* neue Methoden(+ Tests) AList: intersect_AList, subset_AList, **justAList**
* neue Methoden(+ Tests) Intervals: (union_interval), intersect_Interval, contains_Interval

***
`Fragen:`
* **justAList**: Hilfsfunktion um aus einem AOption Ausdruck mit dem Wert weiter zu rechnen (ohne die äußere AOption-Hülle)
   * z.B. Loop mit xs = aTail(xs) // wobei aTail als Rückgabe AOption[AList] hat
   * wie geht man dann mit ANone um?
   * gibt es eine elegantere Möglichkeit
* Loop - Beispiel: "Loop Concrete 1 (AMaybe)"-> isNil wirft AUnknonw
   * gehe jetzt einmal noch in die Loop und dann direkt zu assert
   * Schleife soll nicht abgebrochen werden bis isNil(xs) == true 
* soll assert mit ABool Werten arbeiten=
   * -> überschreiben von == und !=
* Wir gehen davon aus, dass Intervalle geordnet dargestellt werden 
   * [0, 10] und nicht [10, 0] 
   * oder doch noch eine Methode zur Überprüfung einbauen?
