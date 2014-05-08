## Relative Jump Tables (rjt_xxx)

Unfortunately, IDA's IDC export feature does not properly export what we call "Relative Jump Tables", when they are after address 0xFFFF. We have to fix them with a dedicated idc script : fixrjts.idc. It means that **for every newly defined RJT in the IDB after address 0xFFFF, this RJT needs the corresponding commands in fixrjts.idc**.


## Branch Tables (bt_xxx)

Same as RJTs : **for every newly defined BT in the IDB after address 0xFFFF, this BT needs the corresponding commands in fixbts.idc**.


## Relative Pointer Tables (rpt_xxx)

Same as RJTs and BTs : **for every newly defined RPT in the IDB after address 0xFFFF, this RPT needs the corresponding commands in fixrpts.idc**.