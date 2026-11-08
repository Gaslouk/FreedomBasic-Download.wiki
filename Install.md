# Installation guide

*Written for release 638 and later. Files are on the repository's **Releases** page.*

## Which file do I need?

| File | What it is |
|---|---|
| `FreedomBasic64.exe` | Windows IDE, 64-bit (recommended) |
| `FreedomBasic32.exe` | Windows IDE, 32-bit |
| `FreedomBasic_Linux_b638.tar.gz` | Linux (x86-64): runs programs, includes the Designer, no editor window |
| `FreedomDesigner.1.42_LB.zip` | The form designer, with its `icons` folder |

## Windows
1. Download `FreedomBasic64.exe` (or the 32-bit file) from Releases.
2. Save it anywhere (for example `C:\FreedomBasic\`) and double-click it. **No installer is needed** and the Visual C++ Redistributable is **not** required.
3. The free year starts the first time you run it. After the first year, without a license, programs up to 1800 lines still run (counted after `$INCLUDE` expansion); creating `.exe` files needs a license.

### Check that the download is intact (optional)
Each release lists a SHA-256 value for every file. In a Command Prompt:

```
certutil -hashfile FreedomBasic64.exe SHA256
```

Compare the result with the value in the release notes.

## Linux
Needs a 64-bit Linux desktop.

```
tar xzf FreedomBasic_Linux_b638.tar.gz
cd FreedomBasic_Linux_b638
./freedom program.bas
```

The package contains the SDL3 libraries, the Designer (`./freedom-designer`) and an example game. The Linux version runs programs; it has no editor window and no license limits. To check the download:

```
sha256sum FreedomBasic_Linux_b638.tar.gz
```

## Freedom Designer
1. Unzip `FreedomDesigner.1.42_LB.zip`. Keep the `icons` folder **next to** the designer, with its `.bmp` files directly inside it. Without it the palette still works, but without pictures.
2. Open the designer **with Freedom Basic** (it uses Freedom Basic extensions, so it does not run on Liberty BASIC).

## First program
Open Freedom Basic, type `print "Hello"` and press **Shift+F5** (or the green Run button).

## Problems?
See [[Status|Status]] for what works and what does not, and send bug reports to the e-mail address on the download page.

---

## Ελληνικά

# Οδηγός εγκατάστασης

*Γράφτηκε για την έκδοση 638 και μεταγενέστερες. Τα αρχεία βρίσκονται στη σελίδα **Releases** του repository.*

## Ποιο αρχείο χρειάζομαι;

| Αρχείο | Τι είναι |
|---|---|
| `FreedomBasic64.exe` | IDE για Windows, 64-bit (προτείνεται) |
| `FreedomBasic32.exe` | IDE για Windows, 32-bit |
| `FreedomBasic_Linux_b638.tar.gz` | Linux (x86-64): τρέχει προγράμματα, περιλαμβάνει τον Designer, χωρίς παράθυρο editor |
| `FreedomDesigner.1.42_LB.zip` | Ο σχεδιαστής φορμών, με τον φάκελο `icons` |

## Windows
1. Κατέβασε το `FreedomBasic64.exe` (ή το 32-bit) από τα Releases.
2. Αποθήκευσέ το οπουδήποτε (π.χ. `C:\FreedomBasic\`) και κάνε διπλό κλικ. **Δεν χρειάζεται εγκατάσταση** και το Visual C++ Redistributable **δεν** απαιτείται.
3. Το δωρεάν έτος ξεκινά την πρώτη φορά που θα το τρέξεις. Μετά το πρώτο έτος, χωρίς άδεια, τρέχουν προγράμματα έως 1800 γραμμές (μετρημένες μετά την επέκταση του `$INCLUDE`)· η δημιουργία αρχείων `.exe` θέλει άδεια.

### Έλεγχος ότι το αρχείο δεν αλλοιώθηκε (προαιρετικό)
Κάθε έκδοση αναφέρει μια τιμή SHA-256 για κάθε αρχείο. Σε Command Prompt:

```
certutil -hashfile FreedomBasic64.exe SHA256
```

Σύγκρινε το αποτέλεσμα με την τιμή στις σημειώσεις της έκδοσης.

## Linux
Χρειάζεται 64-bit επιτραπέζιο Linux.

```
tar xzf FreedomBasic_Linux_b638.tar.gz
cd FreedomBasic_Linux_b638
./freedom program.bas
```

Το πακέτο περιέχει τις βιβλιοθήκες SDL3, τον Designer (`./freedom-designer`) και ένα παιχνίδι-παράδειγμα. Η έκδοση Linux τρέχει προγράμματα· δεν έχει παράθυρο editor και δεν έχει όρια άδειας. Για έλεγχο του αρχείου:

```
sha256sum FreedomBasic_Linux_b638.tar.gz
```

## Freedom Designer
1. Αποσυμπίεσε το `FreedomDesigner.1.42_LB.zip`. Κράτα τον φάκελο `icons` **δίπλα** στον designer, με τα αρχεία `.bmp` απευθείας μέσα του. Χωρίς αυτόν η παλέτα δουλεύει, αλλά χωρίς εικόνες.
2. Άνοιξε τον designer **με το Freedom Basic** (χρησιμοποιεί επεκτάσεις του Freedom Basic, οπότε δεν τρέχει στο Liberty BASIC).

## Πρώτο πρόγραμμα
Άνοιξε το Freedom Basic, γράψε `print "Hello"` και πάτα **Shift+F5** (ή το πράσινο κουμπί Run).

## Προβλήματα;
Δες τη σελίδα [[Status|Status]] για το τι δουλεύει και τι όχι, και στείλε αναφορές σφαλμάτων στη διεύθυνση e-mail της σελίδας λήψης.
