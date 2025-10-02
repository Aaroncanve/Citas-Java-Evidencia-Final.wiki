INICIO
  Db.init()
  Db.loadAll(doctores, pacientes, citas)
  intentos = 0
  MIENTRAS intentos < 3
    leer usuario, pass
    SI login(usuario, pass) ES verdadero -> SALIR del ciclo
    SINO intentos++
  SI intentos == 3 -> FIN

  REPETIR
    mostrar menú
    leer opción
    SEGÚN opción
      1: leer nombre, especialidad; generar id; guardar doctor; Db.saveDoctores()
      2: leer nombre; generar id; guardar paciente; Db.savePacientes()
      3: elegir doctor; elegir paciente; leer fecha/hora y motivo;
         validar conflicto (mismo doctor o paciente a misma hora);
         SI no hay conflicto -> generar id; guardar cita; Db.saveCitas()
      4: listar doctores
      5: listar pacientes
      6: listar citas
      7: salir = verdadero
  HASTA salir == verdadero

  Db.saveAll(...)
FIN
