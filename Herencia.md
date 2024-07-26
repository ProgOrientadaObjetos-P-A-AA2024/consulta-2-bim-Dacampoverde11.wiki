# Herencia y polimorfismo en Python
## Herencia

La herencia en Python es un mecanismo que permite crear nuevas clases (subclases o clases hijas) a partir de clases existentes (superclases o clases padres). Esta relación se establece mediante la palabra clave class seguida del nombre de la subclase y, entre paréntesis, el nombre de la superclase.

Beneficios clave de la herencia:
Reutilización de código: Evita repetir código al permitir que las subclases hereden atributos y métodos de la superclase.

Organización del código: Facilita la creación de jerarquías de clases que reflejan las relaciones entre objetos del mundo real.

Extensibilidad: Permite agregar nuevas funcionalidades a las clases existentes sin modificar el código original.

Conceptos clave:
Método __init__()
El método especial __init__() se utiliza para inicializar los atributos de un objeto. En las subclases, se puede llamar al método __init__() de la superclase utilizando super().__init__() para inicializar los atributos heredados.

Ejemplo: 
![image](https://github.com/user-attachments/assets/7f4121f2-1575-4b3e-9455-98abbc4a3339)

### Sobreescritura de métodos
Las subclases pueden redefinir métodos heredados de la superclase para proporcionar una implementación específica.
Las subclases pueden redefinir métodos heredados de la superclase para proporcionar una implementación específica.

![image](https://github.com/user-attachments/assets/5173a54d-4981-4fc4-b292-421089cd51fa)

### Herencia múltiple
Python permite que una clase herede de múltiples superclases. Aunque esto debe usarse con precaución para evitar ambigüedades y el problema del "diamante" en la herencia múltiple.

![image](https://github.com/user-attachments/assets/77310ada-f8aa-41c9-809c-cb4642c39151)

### Aspectos avanzados de la herencia
Uso de super()
El uso de super() es particularmente importante en el caso de herencia múltiple. Python utiliza el Método de Resolución de Orden (MRO) para determinar el orden en el cual se deben llamar las superclases.

![image](https://github.com/user-attachments/assets/65374192-c51e-42c0-a880-49849542deba)
