

## Relative Jump Tables

Unfortunately, IDA's IDC export feature does not properly export what we call "Relative Jump Tables". We have to fix them with a dedicated idc script : fixrjts.idc. It means that **for every newly defined RJT in the IDB, this RJT needs the corresponding commands in fixrjts.idc**.