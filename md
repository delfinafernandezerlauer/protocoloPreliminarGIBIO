```mermaid
flowchart TD

%% ==== PREVISITA ====
S0([Inicio]) --> S1[Enviar mail con encuesta]
S1 --> S2[Encuesta completada]
S2 --> S3[Programar cita en consultorio]
S3 --> S4[Indicar analisis de laboratorio a traer]
S4 --> S5[Recordatorio 24-48 h antes]
S5 --> S6[Llegada al consultorio]
S6 --> S7[Recepcion y verificacion de resultados de laboratorio]
S7 --> S8[Esperar 5 min sentado para reposo]

%% ==== ANTROPOMETRIA ====
S8 --> A0[Antropometria - iniciar]
A0 --> A1[Altura]
A1 --> A2[Perimetro de cintura]
A2 --> A3[Peso]
A3 --> A4[Composicion corporal bioimpedancia o pliegues]

%% ==== FUNCIONAL EN REPOSO (BICICLETA) ====
A4 --> F0[Funcional en reposo bicicleta]
F0 --> F1[Ajustar altura de asiento y postura]
F1 --> F2[Presion arterial reposo]
F2 --> F3[Saturacion O2 reposo]
F3 --> F4[Frecuencia cardiaca reposo]

%% ==== MINI ERGO 1 MIN ====
F4 --> E0[Mini ergo 1 min iniciar]
E0 --> E1[Pedaleo 1 min a carga fija]
E1 --> E2[Presion arterial post esfuerzo]
E2 --> E3[Frecuencia cardiaca post esfuerzo]
E3 --> E4[Frecuencia cardiaca a 1 min recuperacion]

%% ==== CAMILLA / CLINICO ====
E4 --> C0[Camilla iniciar]
C0 --> C1[ECG]
C1 --> C2[Presion aortica central]
C2 --> C3[Rigidez arterial PWV]
C3 --> C4[Variabilidad de frecuencia cardiaca HRV 5 min]

%% ==== CIERRE / INFORME ====
C4 --> R0[Cargar todos los datos en planilla]
R0 --> R1[Generar tabla resumen para el paciente]
R1 --> R2[Emitir informe PDF]
R2 --> R3[Enviar informe por mail antes de salida]
R3 --> R4[Confirmar recepcion del mail]
R4 --> END([Fin])
