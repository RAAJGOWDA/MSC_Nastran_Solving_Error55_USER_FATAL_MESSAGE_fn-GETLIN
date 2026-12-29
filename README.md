This issue happens when the .dat file references the wrong .bdf file name during a Nastran run. To resolve it:
1. Check the include folder to confirm the exact .bdf file name.
2. Update the INCLUDE entry in the .dat file with the valid name.
3. Rerun the Nastran analysis.
