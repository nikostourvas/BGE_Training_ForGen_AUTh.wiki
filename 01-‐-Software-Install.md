# Βήμα 0 - (μόνο για Windows 10-11)

Δείτε το βίντεο εγκατάστασης.

[![Watch the video](https://github.com/user-attachments/assets/1bf47bdf-2ebc-4e63-9e9d-daedc9635638)](https://youtu.be/LkKXGw5-ntA?si=5mJipHJm936QEO9p)


Έαν διαθέτετε υπολογιστή με Apple macos ή linux προχωρήστε στο Βήμα 1.

Γράφουμε στη μπάρα αναζήτησης
```
cmd
```

![image](https://github.com/user-attachments/assets/b78848f3-29fb-4519-aa06-30f2858df31e)


Στο τερματικό που θα ανοίξει δίνουμε την παρακάτω εντολή. Μπορείτε να αντιγράψετε όλες τις εντολές και να τις επικολλήσετε στο τερματικό χρησιμοποιώντας δεξί-κλίκ.
```
wsl --install
```
Αποδεχόμαστε τα αναδυόμενα παράθυρα και όταν η διαδικασία ολοκληρωθεί κάνουμε επανεκκίνηση.

Μόλις ολοκληρωθεί η επανεκκίνηση, η διαδικασία εγκατάστασης θα συνεχιστεί. Όταν ολοκληρωθεί η εγκατάσταση, το παράθυρο υποδοχής για το Windows Subsystem for Linux θα εμφανιστεί. 

Από το μενού έναρξης, επιλέγουμε το Ubuntu.

![image](https://github.com/user-attachments/assets/8be5f719-17d8-4463-b2ac-c68aba0c40d5)


Στο τερματικό που θα εμφανιστεί, δηλώνουμε ένα username και κωδικό. Στα windows 11 το username είναι προσυμπληρωμένο αλλά μπορούμε να το αλλάξουμε. Αφου γράψουμε το username μας πατάμε enter.

Έπειτα συμπληρώνουμε τον κωδικό μας και πατάμε enter. Θα μας ζητηθεί να συμπληρώσουμε τον κωδικό μας δύο φορές για επιβεβαίωση.

***
ΠΡΟΣΟΧΗ!!! Για λόγους ασφαλείας, όταν πληκτρολογούμε τον κωδικό μας δεν εμφανίζεται καμία οπτική επιβεβαίωση. 
***

# Βήμα 1 - Εγκατάσταση περιβάλλοντος conda
Ανοίγουμε ένα τερματικό Ubuntu (αν χρησιμοποιούμε Windows) ή το τερματικό του λειτουργικού μας συστήματος σε Apple macos ή linux και δίνουμε τις παρακάτω εντολές. 
***
_Θυμηθείτε ότι μπορείτε να αντιγράψετε και να επικολλήσετε τις εντολές στο τερματικό με δεξί κλίκ._ 
***
```bash
curl -L https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh -o Miniforge3-Linux-x86_64.sh
```

```bash
bash Miniforge3-Linux-x86_64.sh
```

Στις ερωτήσεις που θα σας ζητηθούν

Γράψτε `yes` και πατήστε enter

Έπειτα κλείστε το τερματικό και ανοίξτε ένα καινούργιο από το μενού έναρξης πατώντας την επιλογή Ubuntu.

# Βήμα 2 - Εγκατάσταση λογισμικού
Θα δημιουργήσουμε ένα νέο φάκελο δίνοντας την εντολή:
```bash
mkdir bge_course
```

και στη συνέχεια εκτελούμε τις εντολές
```bash
cd bge_course
```

```bash
curl -O https://raw.githubusercontent.com/nikostourvas/BGE_Training_ForGen_AUTh/refs/heads/main/environment.yaml
```

```bash
conda activate base
```

```bash
mamba env create --name bge_course --file environment.yaml
```

# Βήμα 3 - Εγκατάσταση R & RStudio

Δείτε το βίντεο εγκατάστασης.

[![Watch the video](https://github.com/user-attachments/assets/d790dad1-b91d-4563-986c-e8840a29302b)](https://youtu.be/SRv1Wz4j9HQ?si=2-Zvhv49JAf076U9)


Κατεβάζουμε τη γλώσσα προγραμματισμού R επιλέγοντας το κατάλληλο αρχείο για το λειτουργικό μας σύστημα από το σύνδεσμο:

[https://cran.rstudio.com/](https://cran.rstudio.com/)
 

![image](https://github.com/user-attachments/assets/e6f84fda-8186-42d7-8b88-3445d62b391a)
Έπειτα εγκαθιστούμε το R-Studio, κατεβάζοντας το κατάλληλο αρχείο από τον παρακάτω σύνδεσμο και εκτελώντας το.

[https://posit.co/download/rstudio-desktop/](https://posit.co/download/rstudio-desktop/)


Τέλος εγκαθιστούμε τα εξής στατιστικά πακέτα από το **τερματικό του R-Studio** με την εξής εντολή:
```R
install.packages(c("tidyverse", "pcadapt"))