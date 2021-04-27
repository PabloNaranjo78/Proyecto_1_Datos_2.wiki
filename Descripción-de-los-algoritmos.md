## Algoritmos implementados

En el caso de C! la prioridad se basó en la unificación del acceso a los recursos que provee la memoria. Por esta razón, clases como "MemoryLayout" funcionan como un interfaz más simple en el programa, la cual es capaz de acceder a todos los gestores de memoria y obtener los datos solicitados. 


Las peticiones de datos y su procesamiento de memoria se realizan en otra clase unificada de interprete, en la que desde un código fuente y por medio de una relación de composición, se utiliza un lector de líneas para dividir el problema y poder tratar las operaciones que se demanden en el código, las cuales van desde declaraciones y asignaciones hasta operaciones aritméticas y referencias de memoria.

    string LineReader::searchAssign(string line) {
        bool start = false, got_first = false;
        string assign_value = "";
        for (int i=0; i<line.length(); i++){
            if (line[i] == '=' && !start){
                start = true;
            }else if(start && line[i] == '='){
                cout << "Error, no se permite esta operacion" << endl;
            }else if(start && (isalpha(line[i]) || line[i] == '.' || isdigit(line[i])) || line[i] == '(' || line[i] == ')' || line[i] == '+' || line[i] == '-' || line[i] == '/' || line[i] == '*'){
                if (!got_first){
                    got_first = true;
                }
                assign_value += line[i];
            }
            else if(start && got_first && line[i] == ' ' && line[i] == '   '){
                start = false;
            }
            else if(!start && got_first && (isalpha(line[i]) || line[i] == '.' || isdigit(line[i]))){
                cout << "Error, no deberia de separar esa seccion" << endl;
            }
    
        }
        cout << "Valor de asignacion: " << assign_value << endl;
        return assign_value;
    }

Cada línea procesada envía los datos de salida y la actualización del estado de la memoria por medio de una clase gestora de Json. Estos datos se apilan en un único envío por parte del servidor al cliente, con el fin de que los cambios sean vistos en pantalla.

    void JsonManager::addDatatoJson(int _counter, string ramDir, string ramValue, string ramTag, string ramRef,
                                      string logText) {
    
        counter+= _counter;
        list["ramDir"]+= ramDir;
        list["ramValue"] += ramValue;
        list["ramTag"] += ramTag;
        list["ramRef"] += ramRef;
       // list["stdOutText"] += stdoutText;
        list["logText"] += logText;
    
        std::cout<<"Se añade una tanda   " <<ramDir<<std::endl;
    
    }


Por último, para ejemplificar todo lo expuesto en esta sección de algoritmos, se muestra el diagrama de clases donde se puede ver de forma más clara la relación estática por parte de las clases del programa y como estas acceden a sus recursos mutuamente.

![](https://github.com/PabloNaranjo78/Proyecto_1_Datos_2/blob/master/Images/Diagrama%20de%20Clases%20Proyecto%201%20Datos%202%20(3).png)
