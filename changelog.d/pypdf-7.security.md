- pypdf von 6.21.4 auf 7.4.2 gehoben und behebt damit GHSA-vxwm-8m4v-3m2w
  (CVE-2026-150312, DoS über CMap-Einträge, betroffen < 7.2.0). Die
  Untergrenze in `apps/api/pyproject.toml` steigt von `pypdf>=5` auf
  `pypdf>=7.2.0`, damit ein Lock-Neubau nicht auf eine verwundbare Version
  zurückfallen kann. 7.4.2 statt 7.2.0, weil 7.3.1 und 7.4.x weitere
  Härtungen mitbringen (CMap-Begrenzung für `/ToUnicode`, ASCII85-Speicher).
  pypdf ist über Nutzereingaben erreichbar: der WorkArea-Ingest extrahiert
  Text aus hochgeladenen PDFs. Ein neuer Test hält fest, dass unlesbare
  PDF-Bytes mit `422` und "PDF nicht lesbar." antworten.
