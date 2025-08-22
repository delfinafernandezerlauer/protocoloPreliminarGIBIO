```mermaid


%% PRIMERA VERSION: EXTENDIDA HACIA ABAJO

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


%%% SEGUNDA VERSION - Colores y separacion en instancias + tiempos

flowchart TD
 subgraph PRE["Pre-consulta"]
        S0(["Inicio"])
        S1["Enviar mail con encuesta (5 min)"]
        S2["Encuesta completada (variable)"]
        S3["Programar cita en consultorio"]
        S4["Indicar análisis de laboratorio a traer"]
        S5["Recordatorio 24-48 h antes"]
        S6["Llegada al consultorio"]
  end
 subgraph EVAL["Evaluación en consultorio"]
        S7["Recepción y verificación de resultados (10 min)"]
        S8["Reposo sentado 5 min"]
        A0["Antropometría - iniciar"]
        A1["Altura (2 min)"]
        A2["Perímetro de cintura (2 min)"]
        A3["Peso (2 min)"]
        A4["Composición corporal (5 min)"]
        F0["Prueba funcional reposo en bicicleta"]
        F1["Ajustar altura y postura (2 min)"]
        F2["Presión arterial reposo (2 min)"]
        F3["Saturación O₂ reposo (2 min)"]
        F4["Frecuencia cardíaca reposo (2 min)"]
        E0["Mini ergo 1 min - iniciar"]
        E1["Pedaleo 1 min a carga fija"]
        E2["Presión arterial post esfuerzo (2 min)"]
        E3["Frecuencia cardíaca post esfuerzo (2 min)"]
        E4["Frecuencia cardíaca a 1 min recuperación (2 min)"]
        C0["Camilla"]
        C1["ECG (10 min)"]
        C2["Presión aórtica central (5 min)"]
        C3["Rigidez arterial VOP (10 min)"]
        C4["Variabilidad de frecuencia cardíaca HRV 5 min"]
  end
 subgraph PROC["Procesamiento de resultados"]
        R0["Cargar datos en planilla (10 min)"]
        R1["Generar tabla resumen (10 min)"]
        R2["Emitir informe PDF (15 min)"]
        R3["Enviar informe por mail (5 min)"]
        R4["Confirmar recepción del mail (5 min)"]
        END(["Fin"])
  end
    S0 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
    S6 --> S7
    S7 --> S8
    S8 --> A0
    A0 --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> F0
    F0 --> F1
    F1 --> F2
    F2 --> F3
    F3 --> F4
    F4 --> E0
    E0 --> E1
    E1 --> E2
    E2 --> E3
    E3 --> E4
    E4 --> C0
    C0 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> C4
    C4 --> R0
    R0 --> R1
    R1 --> R2
    R2 --> R3
    R3 --> R4
    R4 --> END

     S0:::Admin
     S1:::Admin
     S2:::Paciente
     S3:::Admin
     S4:::Admin
     S5:::Admin
     S6:::Paciente
     S7:::Admin
     S8:::Paciente
     A0:::Tecnico
     A1:::Tecnico
     A2:::Tecnico
     A3:::Tecnico
     A4:::Tecnico
     F0:::Tecnico
     F1:::Tecnico
     F2:::Medico
     F3:::Medico
     F4:::Medico
     E0:::Tecnico
     E1:::Tecnico
     E2:::Medico
     E3:::Medico
     E4:::Medico
     C0:::Paciente
     C1:::Medico
     C2:::Medico
     C3:::Medico
     C4:::Medico
     R0:::Admin
     R1:::Admin
     R2:::Admin
     R3:::Admin
     R4:::Admin
     END:::Admin
    classDef Admin stroke:#374D7C, fill:#E2EBFF, color:#374D7C
    classDef Tecnico stroke:#8E2236, fill:#FFDFE5, color:#8E2236
    classDef Medico stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
    classDef Paciente stroke:#999999, fill:#EEEEEE, color:#000000


