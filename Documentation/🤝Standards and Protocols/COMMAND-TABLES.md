# Command tables

A script made this list from the `.komand` files: 82 entries.
Do not edit by hand.


## `4263A/4263A.komand` — 4263A


### set (50)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Primary_Parameter` | `:CALCulate1:FORMat <param>` | enum | yes |
| `Primary_Parameter_CP` | `:CALCulate1:FORMat CP` |  | yes |
| `Primary_Parameter_CS` | `:CALCulate1:FORMat CS` |  | yes |
| `Primary_Parameter_LP` | `:CALCulate1:FORMat LP` |  | yes |
| `Primary_Parameter_LS` | `:CALCulate1:FORMat LS` |  | yes |
| `Primary_Parameter_MLIN` | `:CALCulate1:FORMat MLIN` |  | yes |
| `Primary_Parameter_REAL` | `:CALCulate1:FORMat REAL` |  | yes |
| `Limit_Lower` | `:CALCulate1:LIMit:LOWer <limit>` | numeric | yes |
| `Limit_State` | `:CALCulate1:LIMit:STATe <state>` | bool | yes |
| `Limit_State_OFF` | `:CALCulate1:LIMit:STATe OFF` |  | yes |
| `Limit_State_ON` | `:CALCulate1:LIMit:STATe ON` |  | yes |
| `Limit_Upper` | `:CALCulate1:LIMit:UPPer <limit>` | numeric | yes |
| `Secondary_Parameter` | `:CALCulate2:FORMat <param>` | enum | yes |
| `Secondary_Parameter_D` | `:CALCulate2:FORMat D` |  | yes |
| `Secondary_Parameter_IMAG` | `:CALCulate2:FORMat IMAG` |  | yes |
| `Secondary_Parameter_PHAS` | `:CALCulate2:FORMat PHAS` |  | yes |
| `Secondary_Parameter_Q` | `:CALCulate2:FORMat Q` |  | yes |
| `Secondary_Parameter_REAL` | `:CALCulate2:FORMat REAL` |  | yes |
| `Display_State` | `:DISPlay:STATe <state>` | bool | yes |
| `Display_State_OFF` | `:DISPlay:STATe OFF` |  | yes |
| `Display_State_ON` | `:DISPlay:STATe ON` |  | yes |
| `Init_Continuous` | `:INITiate:CONTinuous <state>` | bool | yes |
| `Init_Continuous_OFF` | `:INITiate:CONTinuous OFF` |  | yes |
| `Init_Continuous_ON` | `:INITiate:CONTinuous ON` |  | yes |
| `Average_Count` | `:SENSe:AVERage:COUNt <count>` | integer | yes |
| `Voltage_Range_Auto` | `:SENSe:FIMPedance:RANGe:AUTO <state>` | bool | yes |
| `Voltage_Range_Auto_OFF` | `:SENSe:FIMPedance:RANGe:AUTO OFF` |  | yes |
| `Voltage_Range_Auto_ON` | `:SENSe:FIMPedance:RANGe:AUTO ON` |  | yes |
| `Current_Range` | `:SENSe:FIMPedance:RANGe:UPPer <range>` | numeric | yes |
| `Measurement_Function_FADM` | `:SENSe:FUNCtion "FADM"` |  | yes |
| `Measurement_Function_FIMP` | `:SENSe:FUNCtion "FIMP"` |  | yes |
| `Measurement_Function` | `:SENSe:FUNCtion <function>` | enum | yes |
| `Set_Test_Frequency` | `:SOURce:FREQuency <freq>` | numeric | yes |
| `Set_Test_Level` | `:SOURce:VOLTage <level>` | numeric | yes |
| `Set_Bias_Voltage` | `:SOURce:VOLTage:OFFSet <volt>` | numeric | yes |
| `Set_Bias_State` | `:SOURce:VOLTage:OFFSet:STATe <state>` | bool | yes |
| `Set_Bias_State_OFF` | `:SOURce:VOLTage:OFFSet:STATe OFF` |  | yes |
| `Set_Bias_State_ON` | `:SOURce:VOLTage:OFFSet:STATe ON` |  | yes |
| `Set_Beeper` | `:SYSTem:BEEPer:STATe <state>` | bool | yes |
| `Set_Beeper_OFF` | `:SYSTem:BEEPer:STATe OFF` |  | yes |
| `Set_Beeper_ON` | `:SYSTem:BEEPer:STATe ON` |  | yes |
| `Key_Lock` | `:SYSTem:KLOCk <state>` | bool | yes |
| `Key_Lock_OFF` | `:SYSTem:KLOCk OFF` |  | yes |
| `Key_Lock_ON` | `:SYSTem:KLOCk ON` |  | yes |
| `Trigger_Delay` | `:TRIGger:DELay <seconds>` | numeric | yes |
| `Trigger_Source` | `:TRIGger:SOURce <source>` | enum | yes |
| `Trigger_Source_BUS` | `:TRIGger:SOURce BUS` |  | yes |
| `Trigger_Source_EXT` | `:TRIGger:SOURce EXT` |  | yes |
| `Trigger_Source_INT` | `:TRIGger:SOURce INT` |  | yes |
| `Trigger_Source_MAN` | `:TRIGger:SOURce MAN` |  | yes |

### do (6)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  |  |
| `Reset_Device` | `*RST` |  |  |
| `Trigger_Bus` | `*TRG` |  |  |
| `Correction_Open` | `:SENSe:CORRection:COLLect STANdard1` |  | yes |
| `Correction_Short` | `:SENSe:CORRection:COLLect STANdard2` |  | yes |
| `Trigger_Immediate` | `:TRIGger` |  |  |

### nab (20)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Read_IDN` | `*IDN?` |  |  |
| `Learn_Settings` | `*LRN?` |  |  |
| `Get_Operation_Complete` | `*OPC?` |  |  |
| `Self_Test` | `*TST?` |  |  |
| `Get_Primary_Parameter` | `:CALCulate1:FORMat?` |  |  |
| `Get_Secondary_Parameter` | `:CALCulate2:FORMat?` |  |  |
| `Get_Init_Continuous` | `:INITiate:CONTinuous?` |  |  |
| `Get_Measurement_Function` | `:SENSe:FUNCtion?` |  |  |
| `lcr_reading` | `:SENSe:FUNCtion?;:FETCh?` |  |  |
| `Get_Test_Frequency` | `:SOURce:FREQuency?` |  |  |
| `Get_Test_Level` | `:SOURce:VOLTage?` |  |  |
| `Get_Error_Queue` | `:SYSTem:ERRor?` |  |  |
| `Get_Trigger_Source` | `:TRIGger:SOURce?` |  |  |
| `Measure_Reading` | `:TRIGger;*WAI;:FETCh?` |  | yes |
| `Nab_All_C` | `:TRIGger;*WAI;:FETCh?` |  | yes |
| `Nab_All_G` | `:TRIGger;*WAI;:FETCh?` |  | yes |
| `Nab_All_L` | `:TRIGger;*WAI;:FETCh?` |  | yes |
| `Nab_All_R` | `:TRIGger;*WAI;:FETCh?` |  | yes |
| `Nab_All_S` | `:TRIGger;*WAI;:FETCh?` |  | yes |
| `Nab_All_Z` | `:TRIGger;*WAI;:FETCh?` |  | yes |

### rig (6)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Rig_All_C` | `:SENSe:FUNCtion "FADM";:TRIGger:SOURce BUS;:INITiate:CONTinuous ON;:CALCulate1:FORMat CP;:CALCulate2:FORMat D;:SOURce:FREQuency <freq>;:SOURce:VOLTage <level>` | numeric | yes |
| `Rig_All_S` | `:SENSe:FUNCtion "FADM";:TRIGger:SOURce BUS;:INITiate:CONTinuous ON;:CALCulate1:FORMat MLIN;:CALCulate2:FORMat PHAS;:SOURce:FREQuency <freq>;:SOURce:VOLTage <level>` | numeric | yes |
| `Rig_All_G` | `:SENSe:FUNCtion "FADM";:TRIGger:SOURce BUS;:INITiate:CONTinuous ON;:CALCulate1:FORMat REAL;:CALCulate2:FORMat IMAG;:SOURce:FREQuency <freq>;:SOURce:VOLTage <level>` | numeric | yes |
| `Rig_All_L` | `:SENSe:FUNCtion "FIMP";:TRIGger:SOURce BUS;:INITiate:CONTinuous ON;:CALCulate1:FORMat LS;:CALCulate2:FORMat Q;:SOURce:FREQuency <freq>;:SOURce:VOLTage <level>` | numeric | yes |
| `Rig_All_Z` | `:SENSe:FUNCtion "FIMP";:TRIGger:SOURce BUS;:INITiate:CONTinuous ON;:CALCulate1:FORMat MLIN;:CALCulate2:FORMat PHAS;:SOURce:FREQuency <freq>;:SOURce:VOLTage <level>` | numeric | yes |
| `Rig_All_R` | `:SENSe:FUNCtion "FIMP";:TRIGger:SOURce BUS;:INITiate:CONTinuous ON;:CALCulate1:FORMat REAL;:CALCulate2:FORMat IMAG;:SOURce:FREQuency <freq>;:SOURce:VOLTage <level>` | numeric | yes |
