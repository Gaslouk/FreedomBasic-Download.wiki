# Sample programs

The source tree contains about 100 small sample programs (`windows/samples`, `windows/demos`).
They were run once on the Linux build (7 seconds each, no input). "Ran" means no syntax or runtime error was reported; it does **not** mean the output was checked.

* 84 of 95 programs ran without an error message.
* 11 reported an error. Most are because of how the sample is written, not interpreter faults:
  * `ON ERROR GOTO.bas`, `ON ERROR GOTO1.bas`, `ERROR HANDLING.bas`, `test_control_flow.bas`, `test_control_flowQB64.bas` — the handler is reached by normal flow and then runs `resume next` with no error pending ("RESUME NEXT without ERROR").
  * `Full_test.bas` — calls `arraysort`, which is not defined.
  * `TabControlTest..bas` — uses `calldll` into a Windows DLL.
  * `test_inputFun.bas` — needs an input file that is not present.
  * `Untitled.bas`, `hello.bas`, `program.bas` — not plain text BASIC programs.

Windows results are listed here only after they have been run on Windows.

---

## Ελληνικά

# Προγράμματα-παραδείγματα

Το δέντρο του πηγαίου κώδικα περιέχει περίπου 100 μικρά παραδείγματα (`windows/samples`, `windows/demos`).
Έτρεξαν μία φορά στο build Linux (7 δευτερόλεπτα το καθένα, χωρίς είσοδο). «Έτρεξε» σημαίνει ότι δεν αναφέρθηκε συντακτικό ή runtime σφάλμα· **δεν** σημαίνει ότι ελέγχθηκε η έξοδος.

* 84 από 95 προγράμματα έτρεξαν χωρίς μήνυμα σφάλματος.
* 11 ανέφεραν σφάλμα. Στις περισσότερες περιπτώσεις φταίει ο τρόπος που είναι γραμμένο το παράδειγμα, όχι ο διερμηνέας:
  * `ON ERROR GOTO.bas`, `ON ERROR GOTO1.bas`, `ERROR HANDLING.bas`, `test_control_flow.bas`, `test_control_flowQB64.bas` — ο χειριστής σφάλματος εκτελείται και με την κανονική ροή και μετά κάνει `resume next` χωρίς εκκρεμές σφάλμα («RESUME NEXT without ERROR»).
  * `Full_test.bas` — καλεί το `arraysort`, που δεν ορίζεται.
  * `TabControlTest..bas` — χρησιμοποιεί `calldll` σε DLL των Windows.
  * `test_inputFun.bas` — χρειάζεται αρχείο εισόδου που δεν υπάρχει.
  * `Untitled.bas`, `hello.bas`, `program.bas` — δεν είναι απλά προγράμματα κειμένου BASIC.

Τα αποτελέσματα για Windows θα προστεθούν μόνο αφού έχουν τρέξει σε Windows.
