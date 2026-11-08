# Status: what works and what does not

*Written for Windows build 647 and the Linux build from the same source tree. Only things that were actually run are listed as working.*

## Checked and working
* Menu items written without quotes, e.g. `menu #1, &Colors, &red, [colorRed]` (build 642+).
* `files path$, spec$, info$(` (array passed with an open parenthesis) — checked on Linux.
* Changing control fonts at runtime with `"!font ..."` / `font` after `print #tb, "!contents?"` + `input #tb, v$` (build 641+, Windows).
* `reset` as a handler keyword (e.g. `3d_demo.bas`), and `#h name(args)` vs DIM'ed array names (build 640+).
* IDE: Shift+F5 runs, F11 file browser with `[..]` to go up, Ctrl+G go to line, double-click on an `... at line N` message jumps to that line, the line with an error is selected (build 644–646+).
* The text window (mainwin) no longer flickers in a normal-sized window (build 643+).

## Known differences and limits
* **Programs that build BMP headers by hand for Just BASIC** (for example `plasma.bas` from the Just BASIC samples) assume Just BASIC's 24-bit `bmpsave` layout. Liberty BASIC 4.5.1 and Freedom both write a 32-bit BMP (header 40 bytes, data offset 66), so such programs do not draw correctly; in Liberty BASIC 4.5.1 that program also stops with a file-sharing error.
* **`calldll` into Windows DLLs** is not available on Linux ("DLL not loaded").
* **Linux:** the graphics window position/size reported by `posxy` can differ from Windows (a sample using it printed a 0x0 bitmap).
* **License (Windows IDE only):** free for one year; after that programs up to 1800 expanded lines (including `$INCLUDE`) still run. The Linux package has no limits.

## Reported, not yet confirmed
* Arbitrary-length numbers (only double precision is used).
* The text window (mainwin) being shared between runs.

## Reporting problems
Please send bug reports and suggestions to the e-mail address given on the download page, and include a short program that reproduces the problem. For an error message, include the exact code that caused it.

---

## Ελληνικά

# Κατάσταση: τι δουλεύει και τι όχι

*Γράφτηκε για το build 647 των Windows και το build Linux από το ίδιο δέντρο κώδικα. Ως «δουλεύει» αναφέρονται μόνο όσα έχουν πραγματικά τρέξει.*

## Ελέγχθηκαν και δουλεύουν
* Στοιχεία μενού χωρίς εισαγωγικά, π.χ. `menu #1, &Colors, &red, [colorRed]` (build 642+).
* `files path$, spec$, info$(` (πίνακας με ανοιχτή παρένθεση) — ελέγχθηκε στο Linux.
* Αλλαγή γραμματοσειράς σε controls την ώρα εκτέλεσης με `"!font ..."` / `font` μετά από `print #tb, "!contents?"` + `input #tb, v$` (build 641+, Windows).
* Η `reset` ως λέξη χειριστή (π.χ. `3d_demo.bas`) και η διάκριση `#h name(args)` από ονόματα πινάκων DIM (build 640+).
* IDE: Shift+F5 τρέχει το πρόγραμμα, F11 ο περιηγητής αρχείων με `[..]` για επάνω, Ctrl+G μετάβαση σε γραμμή, διπλό κλικ σε μήνυμα `... at line N` πηγαίνει στη γραμμή, και η γραμμή με το σφάλμα επιλέγεται (build 644–646+).
* Το παράθυρο κειμένου (mainwin) δεν αναβοσβήνει πια σε κανονικό μέγεθος παραθύρου (build 643+).

## Γνωστές διαφορές και όρια
* **Προγράμματα που φτιάχνουν μόνα τους επικεφαλίδα BMP για το Just BASIC** (π.χ. το `plasma.bas` από τα samples του Just BASIC) υποθέτουν τη μορφή 24-bit του `bmpsave` του Just BASIC. Το Liberty BASIC 4.5.1 και το Freedom γράφουν 32-bit BMP (επικεφαλίδα 40 bytes, δεδομένα στη θέση 66), οπότε τέτοια προγράμματα δεν ζωγραφίζουν σωστά. Στο Liberty BASIC 4.5.1 το ίδιο πρόγραμμα σταματά επίσης με σφάλμα κοινής χρήσης αρχείου.
* **Το `calldll` σε DLL των Windows** δεν είναι διαθέσιμο στο Linux («DLL not loaded»).
* **Linux:** η θέση/το μέγεθος του παραθύρου γραφικών που επιστρέφει το `posxy` μπορεί να διαφέρει από τα Windows (ένα δείγμα που το χρησιμοποιούσε τύπωσε bitmap 0x0).
* **Άδεια (μόνο IDE Windows):** δωρεάν για ένα χρόνο· μετά, προγράμματα έως 1800 γραμμές μετά την επέκταση (μαζί με `$INCLUDE`) συνεχίζουν να τρέχουν. Το πακέτο Linux δεν έχει όρια.

## Αναφέρθηκαν, δεν έχουν επιβεβαιωθεί ακόμα
* Αριθμοί αυθαίρετου μήκους (χρησιμοποιείται μόνο διπλή ακρίβεια).
* Το παράθυρο κειμένου (mainwin) να είναι κοινό ανάμεσα σε διαδοχικά τρεξίματα.

## Αναφορά προβλημάτων
Στείλτε αναφορές σφαλμάτων και προτάσεις στη διεύθυνση e-mail που αναγράφεται στη σελίδα λήψης και προσθέστε ένα σύντομο πρόγραμμα που αναπαράγει το πρόβλημα. Για μήνυμα σφάλματος, επισυνάψτε τον ακριβή κώδικα που το προκάλεσε.
