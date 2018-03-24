De ce Machine Learning? 
De ce Rețele Neurale și nu pur și simplu euristici? 
De ce nu e de ajuns să am un set de reguli care să se mapeze pe problema pe care o am de rezolvat la un moment dat și mă complic cu toată matematica implicată de disciplina asta care are treabă cu știința calculatoarelor (cam) doar atât cât să transpun toate ideile în cod?

Răspunsul nu este întotdeauna intuitiv, așa cum am putut să observ de curând.
Adevărul este că lumea și problemele reale pe care le-am putea avea de rezolvat sunt dinamice. Nu putem conta nici măcar pe eventuale pattern-uri pe care le putem observa în datele cu care lucrăm. Nu ne putem limita în felul acesta, când avem un întreg domeniu de studiu care ne oferă soluții: algoritmi adaptabili și uneori chiar apropiați de felul cum ar raționa un om în astfel de situații dificil de exprimat printr-un set (uriaș) de reguli și excepții de la acestea.

Ca să obțin niște "raționamente", un element cheie în ML îl reprezintă **datele**.
Algoritmul meu este cuprins într-o adunătură de linii de cod scrise sau importate (cu cap) din biblioteci/frameworks de specialitate vezi [Tensorflow](https://www.tensorflow.org/), [PyTorch](http://pytorch.org/), [Keras](https://keras.io/), [sklearn](https://keras.io/) etc.
Dar el nu va face nimic până nu îi dau o adunătură adică un **set de date** pe care să-l **analizeze**, din care să **învețe** și despre care să tragă **concluzii**.  
În general acest set de date pe care-l avem o să fie împărțit în două - setul de training, care va conține 80% - 90% din dimensiunea setului inițial și setul de test, în care se vor regăsi restul de 10 - 20%  din date.
În cele mai multe cazuri vom mai avea și un **target vector**, care o să ne spună ce ne așteptăm să ne dea algoritmul (așa evaluăm de exemplu dacă învățarea se face corect). În cazul **clasificării**, target vectorul va conține clasa pe care știm că o are fiecare **sample** (imagine de exemplu) din setul de date.

**Notații**
* *Set de training cu N samples*: **x** = {x<sub>1</sub>, x<sub>2</sub>, ..., x<sub>N</sub>} 
* *Target vector*: t
* *Output-uri produse de algoritmul meu de ML*: vectorul **y** ce va fi encodat la fel ca **t**.   
   
**Notă**:  
Trebuie ținut cont de faptul că datele pe care o să le avem la dispoziție pentru **training** (adică **faza de învățare**) nu vor cuprinde decât o mică parte din toate variațiunile pe care le vom putea regăsi în datele respective în viața de zi cu zi. De aceea un aspect important pe care trebuie să-l considerăm când scriem un astfel de algoritm este **puterea sa de generalizare**
  
**Clasificarea algoritmilor de ML, după tehnica de învățare/tipul de date de intrare**:
1. **Învățare Supervizată** - unde vectorul target de care am vorbit mai sus este dat. Acest gen de probleme se împart la rândul lor, după tipul de output, în:  
    1.1. **Clasificare** - ne așteptăm la un output de tip **discret**. De exemplu dacă problema mea se axează pe a face distincția între 10 clase, eu la ieșire vreau să văd un număr de la 1 la 10, nu 1.5.  
    1.2. **Regresie** - aici vedem output-uri continue la ieșire.  
2. **Învățare Nesupervizată** - unde nu avem acel target vector la intrare. Folosim acest tip de învățare pentru unul dintre scopurile de mai jos:  
    2.1. **Clustering** - descoperire de grupuri similare de puncte în setul de traning.  
    2.2. **Density Estimation** - aici vrem să vedem care este distribuția datelor în spațiul de input.  
    2.3. **Visualization** - proiectare date din spații cu mai multe dimensiuni în 2D sau 3D.  
3. **Învățare prin recompensă** - aici lucrurile funcționează un pic diferit, fiind vorba despre o căutare în spațiul soluțiilor (acțiune, stare). La jocuri vom întâlni cel mai frecvent o astfel de abordare când vrem să maximizăm recompensa (scorul).

Deocamdată am primit o introducere destul de pe scurt despre ML și tipurile de învățare delimitate în domeniu. Probabil voi mai adăuga clarificări și informații paginii pe măsură ce mă documentez și găsesc lucruri relevante.
Pagina următoare o să ne arate relativ multă matematică și dacă asta nu ne sperie, sau suntem deschiși la noul flux de informații, aș zice că o să reușim să ne prindem până la urmă care e treaba cu ML-ul ăsta :)