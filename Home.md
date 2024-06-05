Welcome to the Evidencia-final---5-Junio-2024 wiki!

Clases incluidas en el proyecto, junto con su propósito y una descripción de sus métodos y variables:

ConsultorioClínico.java:

- Propósito: Esta clase contiene el método principal `main` que inicia la aplicación del consultorio clínico.
- Métodos y variables:
  - `main(String[] args)`: Este método es el punto de entrada de la aplicación. Inicia la interfaz de usuario y otras funcionalidades del consultorio clínico.

Paciente.java:

- Propósito: Esta clase representa a un paciente del consultorio clínico, almacenando su información personal y médica.
- Variables:
  - `nombre`, `apellido1`, `apellido2`: Almacenan el nombre y los apellidos del paciente.
  - `id`: Almacena el identificador único del paciente.
  - `fecha`: Almacena la fecha de nacimiento del paciente.
  - `patología`: Almacena información sobre la patología del paciente.
- Métodos:
  - Constructores para inicializar los datos del paciente.
  - Métodos `get` y `set` para acceder y modificar los datos del paciente.

Doctores.java:

- Propósito: Esta clase representa a un doctor del consultorio clínico, almacenando su información personal y de trabajo.
- Variables:
  - `nombre`, `apellido1`, `apellido2`: Almacenan el nombre y los apellidos del doctor.
  - `cedula`: Almacena la cédula profesional del doctor.
  - `clave`: Almacena la clave de acceso del doctor.
  - `secre`: Almacena el número de secretaría del doctor.
- Métodos:
  - Constructores para inicializar los datos del doctor.
  - Métodos `get` y `set` para acceder y modificar los datos del doctor.

Consultorio.java:

- Propósito: Esta clase gestiona el acceso a los datos de pacientes y doctores en el consultorio clínico.
- Variables:
  - `pacientes`: Mapa que almacena los pacientes por su ID.
  - `doctores`: Mapa que almacena los doctores por su cédula.
- Métodos:
  - `getInstance()`: Método estático que devuelve una instancia única de la clase.
  - `addPaciente(Paciente x)`: Método para agregar un nuevo paciente al consultorio.
  - `addDoctores(Doctores x)`: Método para agregar un nuevo doctor al consultorio.
  - `getPacientes()`: Método para obtener una lista de todos los pacientes del consultorio.
  - `getDoctores()`: Método para obtener una lista de todos los doctores del consultorio.
  - `getPacientePorID(String ID)`: Método para obtener un paciente por su ID.
  - `getDoctoresPorCedula(String ced)`: Método para obtener un doctor por su cédula.

Agenda.java:

- Propósito: Esta clase gestiona la agenda de citas del consultorio clínico.
- Métodos y variables:
  - `addObserved(Form form)`: Método para agregar un observador al objeto Agenda.
  - `addObserver(Observer o)`: Método para agregar un observador a la lista de observadores del objeto Observable.
  - `refresh()`: Método para notificar a los observadores sobre cambios en la agenda.

Citas.java:

- Propósito: Esta clase representa una cita en el consultorio clínico.
- Variables:
  - `agenda`: Referencia a la agenda de citas.
  - `form`: Referencia al formulario de la cita.
- Métodos:
  - `Citas(Form form, Agenda agenda)`: Constructor para crear una nueva cita.

Form.java:

- Propósito: Esta clase representa el formulario de citas en el consultorio clínico.
- Variables:
  - `citas`: Referencia a la cita asociada al formulario.
  - `agenda`: Referencia a la agenda de citas.
- Métodos:
  - `update(Observable o, Object o1)`: Método implementado de la interfaz Observer para actualizar el formulario cuando hay cambios en la agenda.


