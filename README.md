Questo progetto è stato creato grazie al progetto originale di "vedantkadam", mentre il mio contributo è la modifica e miglioria del codice.

Il codice è tranquillamente recuperabile tramite il suo profilo GitHub al seguente link: https://github.com/vedantkadam/Lung_Cancer_Streamlit/tree/main.

Si consiglia di utilizzare un ambiente virtuale per poter adoperare il tutto (personalmente il tutto ha funzionato con Python 3.10.20).
La creazione dell'ambiente virtuale avviene tramite i seguenti passaggi:
1. Installare Miniconda
2. Creare l'ambiente (venv) con il seguente comando da CMD: conda create -n #nome_ambiente python=3.10.20 anaconda
3. Attivare il venv, sempre da CMD, con il seguente comando: conda activate #nome_ambiente

L'installazione delle librerie richieste per il corretto funzionamento del programma avviene nel seguente modo:
1. Scaricare il file requirements.txt e metterlo nella stessa cartella di tutti gli altri file del progetto
2. Installare le librerie con il seguente comando da CMD: pip install -r requirements.txt

Per l'esecuzione del programma principale (il file app.py) basta:
1. Aprire il terminale CMD con CTRL+MAIUSC+P e selezionare "Create new terminal (With Profile)"
2. Scrivere quanto segue: python -m streamlit run app.py

Le immagini per provare il programma sono nella cartella ctscan_images/test con la possibilità di vedere i polmoni normali e quelli compromessi.
Si possono usare anche radiografie prese da Internet.