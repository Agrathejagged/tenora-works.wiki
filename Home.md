# Modifying Phantasy Star Universe (and Ambition of the Illuminus)

File lists:
* v1: https://github.com/Agrathejagged/tenora-works/wiki/PSU-v1-filelist
* AotI: https://github.com/Agrathejagged/tenora-works/wiki/PSU-AotI-filelist

Naming conventions:
* xf_sn: Map files.
* xf_qe: Mission files (one per combination of layout/difficulty).
* su_en: Enemy files.
* ga/de: Miscellaneous game centric stuff (fog settings, particle effects, UI elements, etc)
* xa: Sound/music

The parser specifically edits .nbl and .afs files. Other tools exist for .adx files already.

For reference purposes:
* The filenames in the DATA directory for the original Phantasy Star Universe are a straight MD5 hash of the original filename.
* The filenames in the DATA directory for Ambition of the Illuminus are an MD5 of the filename with any instance of `.` replaced with `a`, so for instance, `ga_tbl.nbl` is converted to `ga_tblanbl` before being hashed.