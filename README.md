# 🧙‍♂️ AkinatorHP - Il Cappello Parlante

Un'applicazione console in **Python** ispirata al gioco **Akinator**, ambientata nell'universo di **Harry Potter**.  
Il programma pone domande mirate per restringere il campo e dedurre a quale personaggio stai pensando.

Progetto di gruppo fatto da Elisa Locchi, Alice Fulli, Grazia Pagliara.

---

## Caratteristiche

- **Ciclo di gioco interattivo:** domande passo-passo con risposte guidate si/no.
- **Universo di Harry Potter:** personaggi con attributi distintivi (Casa di Hogwarts, ruolo, schieramento, tratti fisici, bacchetta...).
- **Pronto all'uso su terminale:** eseguibile tramite `dotnet run` su Windows, macOS e Linux.

---

## Stack tecnico

- **Linguaggio:** Python (Librerie: Scikit Learn, Pandas, Matplot, Rich, Warnings)
- **IDE:** JetBrains PyCharm
- **Dati:** 2 datasets da Kaggle:
	- "Harry Potter Dataset" (Dataset principale) https://www.kaggle.com/datasets/gulsahdemiryurek/harry-potter-dataset
	- "Harry Potter Characters Dataset" (solo feature "Role" e "Notable traits") https://www.kaggle.com/datasets/angelchaudhary/harry-potter-characters-dataset

---

## Dipendenze

pip install scikit-learn pandas matplotlib rich

---

## Come runnarlo

git clone [https://github.com/Slokovich/AkinatorHP.git](https://github.com/Slokovich/AkinatorHP.git)

cd AkinatorHP

python src/main.py

---

## Struttura del progetto

```text
src/
├── akinator.py        	# Motore di gioco
├── analisi_descrittiva.py     # grafici
├── build_features.py  	# Creazione matrice con feature binarie
├── data_cleaning.py           # Pulizia dataset
├── data_loader.py             # Caricamento dataset
├── data_merging.py            # unione dei due dataset
├── main.py                    # Entry point dell'applicazione
├── questions.py               # dizionario {colonna: domanda}
└── ui.py			# Abbellimenti estetici

