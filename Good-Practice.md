
## Relative Jump Tables

Unfortunately, IDA's IDC export feature does not properly export what we call "Relative Jump Tables", when they are after address 0xFFFF. We have to fix them with a dedicated idc script : fixrjts.idc. It means that **for every newly defined RJT in the IDB after address 0xFFFF, this RJT needs the corresponding commands in fixrjts.idc**.