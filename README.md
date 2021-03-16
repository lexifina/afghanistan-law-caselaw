# Afghanistan: published court decisions in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Afghanistan's case law, which global-law reads at `afghanistan/national/caselaw/`. It is the case-law companion to [lexifina/afghanistan-law](https://github.com/lexifina/afghanistan-law).

Final decisions of Afghan courts (primary courts, courts of appeal and the Supreme Court; criminal, civil, commercial, public-rights and military-crime divisions) that the Supreme Court of Afghanistan published on supremecourt.gov.af in 2020 and 2021 as "decision publication forms" (فارمت نشر احکام قطعی): one form per decision, giving the courts, the parties by initials, the facts, the court's reasoning, the operative part and why it became final. One file per decision, `فیصله-ها/<Solar Hijri year>/<matter>-<number>.md`, in Dari or Pashto as published, with YAML front matter (court, court level, matter, number, date, Solar Hijri date, url, archived copy, source); one commit per decision, in the order the decisions were given, dated 12:00 Asia/Kabul on the day decided.

Currently: 77 decisions from 2019-04-27 to 2021-03-16 (35.5% of the 217 published decision forms found in the Internet Archive's copies of the Court's site); 140 held back.

**Dates.** Each decision is dated by the session date it prints itself ("در جلسه قضائی علنی منعقده تاریخ ١٣٩٩/٨/٢١"), a Solar Hijri date converted exactly to the Gregorian calendar (`Solar-Hijri-date` and `Decided` trailers). A decision whose session date cannot be read, or reads later than the month the Court uploaded it, is held, not guessed.

**Left out.** Family, child and juvenile cases, violence against women, sexual offences, health and asylum matters (any decision whose text or file name names them), duplicates of the same decision, and forms whose text layer cannot be read.

## Source and text

The Supreme Court's own PDFs, read from the copies the Internet Archive's Wayback Machine keeps of supremecourt.gov.af/sites/default/files/ (each file names its original `url` and its `archived_copy`); the Court's current site is not used. The forms are typeset partly in legacy Afghan fonts (Pashto Nazo and similar) whose text layer maps letters to the wrong code points; each glyph is re-read through the embedded font's own character and substitution tables, then the text layer is extracted with pdftotext (no OCR). The form's table labels (نوع واقعه, نص حکم, ...) come in the order the text layer gives them, often after their cells; the wording is unchanged.

## Licence

The decisions are official texts of Afghan courts. Lexifina publishes them unchanged, for free, non-commercial public access, with the source named, and leaves out protected matters; any decision will be removed on request. Lexifina's own contributions (the arrangement, front matter, commit messages and tools) are CC0 1.0.
