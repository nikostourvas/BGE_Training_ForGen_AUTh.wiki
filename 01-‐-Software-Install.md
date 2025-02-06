# Βήμα 0 (μόνο για Windows 10-11)
Γράφουμε στη μπάρα αναζήτησης
```
cmd
```

Στο τερματικό που θα ανοίξει δίνουμε την εντολή
```
wsl --install
```
Αποδεχόμαστε τα αναδυόμενα παράθυρα και όταν η διαδιακασία ολοκληρωθεί κάνουμε επανεκκίνηση.

Μόλις ολοκληρωθεί η επανεκκίνηση, η διαδικασία εγκατάστασης θα συνεχιστεί. Όταν ολοκληρωθεί η εγκατάσταση, το παράθυρο υποδοχής για το Windows Subsystem for Linux θα εμφανιστεί. 

Από το μενού έναρξης, επιλέγουμε το Ubuntu.

Στο τερματικό που θα εμφανιστεί, δηλώνουμε ένα username και κωδικό. Στα windows 11 το username είναι προσυμπληρωμένο αλλά μπορούμε να το αλλάξουμε. Αφου γράψουμε το username μας πατάμε enter.

Συμπληρώνουμε τον κωδικό 

# Βήμα 1 - Εγκατάσταση Snakemake
```
curl -L https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh -o Miniforge3-Linux-x86_64.sh
```

```
bash Miniforge3-Linux-x86_64.sh
```

Όταν ερωτηθείτε το παρακάτω
```
Do you wish the installer to prepend the install location to PATH ...? [yes|no]
```

Γράψτε `yes` και πατήστε enter

