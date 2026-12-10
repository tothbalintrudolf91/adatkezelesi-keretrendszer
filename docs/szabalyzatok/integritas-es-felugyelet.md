# INT – Adatintegritás és felügyelet

| ID | Szabály |
|---|---|
| INT-01 | Mindkét köteten Btrfs fájlrendszert **KELL** használni. |
| INT-02 | Az `Archive`, `Exports` és `Projects` mappákon az adat-checksumot **AJÁNLOTT** bekapcsolni. |
| INT-03 | Adattisztítást (scrubbing) legalább negyedévente, munkaidőn kívül **KELL** ütemezni. |
| INT-04 | S.M.A.R.T. gyorstesztet hetente, kiterjesztett tesztet havonta **AJÁNLOTT** futtatni munkaidőn kívül. |
| INT-05 | E-mail értesítést **KELL** küldeni Rudinak és Zsoltnak: meghajtóhiba/figyelmeztetés, degradált/összeomlott kötet, cache-hiba, szabad hely < 15%, UPS-esemény, mentés- vagy snapshot-hiba, gyanús bejelentkezés. |
| INT-06 | Egy tartalék meghajtót a polcon **AJÁNLOTT** tartani (hot spare nem lehetséges). |
| INT-07 | A NAS-t UPS-re **AJÁNLOTT** kötni biztonságos leállítással. |
| INT-08 | A rendszernaplót legalább 90 napig **AJÁNLOTT** megőrizni. |
| INT-09 | A Security Advisor vizsgálatot havonta **AJÁNLOTT** futtatni. |
