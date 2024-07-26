## Polimorfismo
El polimorfismo permite que objetos de diferentes clases respondan de manera diferente al mismo mensaje. En Python, se manifiesta principalmente a través de la sobrescritura de métodos y el duck typing.

### Sobrescritura de metodos

Como ya se mencionó, las subclases pueden redefinir métodos heredados para proporcionar un comportamiento específico. Esto permite que una misma llamada a un método pueda tener diferentes comportamientos dependiendo del objeto que la reciba.

![image](https://github.com/user-attachments/assets/baa39110-9ab7-408d-a11d-cb9bb35ce2f4)

### Duck typing
En Python, no es necesario que un objeto sea de un tipo específico para que se pueda utilizar en un contexto determinado. Si un objeto "parece un pato" (es decir, tiene los métodos necesarios), entonces se puede tratar como un pato. Esto permite una mayor flexibilidad y facilita la creación de código genérico.

![image](https://github.com/user-attachments/assets/3511bcf2-4d9d-4c84-bb76-3f2e8e06069c)

### Aplicaciones del polimorfismo
**Interfaces**
Se pueden definir interfaces (clases abstractas) que especifican un conjunto de métodos que deben ser implementados por las clases concretas. Esto asegura que las clases concretas cumplan con un contrato específico.

![image](https://github.com/user-attachments/assets/80490eb0-4d70-4b1d-8cd1-49108d376371)

**Colecciones**
Las listas y otras colecciones en Python pueden contener objetos de diferentes tipos, siempre y cuando estos objetos tengan los métodos necesarios para las operaciones de la colección. Esto permite el uso de polimorfismo para tratar colecciones de objetos heterogéneos de manera uniforme.

![image](https://github.com/user-attachments/assets/562edb1b-3080-469e-92e0-6e4fb182a372)

**Bibliografia**
https://www.w3schools.com/python/python_inheritance.asp
https://realpython.com/lessons/inheritance-in-python/
https://apuntes.de/python/herencia-y-polimorfismo-en-python-amplia-la-flexibilidad-de-tus-clases/#gsc.tab=0