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

## Servidor y Cliente 

El Servidor se encarga del manejo del intérprete, por lo que este debe manejar las entradas y salidas de este, pero también poder manejar las entradas y salidas por medio de los sockets hacia el Cliente, para ello, también se apoya del JsonManager para llevar en orden la información analizada. Este se resume en el siguiente método:

void Server::startServer() {
        server_sockaddr.sin_family = AF_INET;
        server_sockaddr.sin_port = htons(port);
    
        server_sockaddr.sin_addr.s_addr = htonl(INADDR_ANY);
    
        if (bind(server,(struct sockaddr*)&server_sockaddr, sizeof(server_sockaddr))==-1){
            cout<<"Error conectando"<<endl;
            return;
        }
        if (listen(server,queue)==-1){
            cout<<"Error escuchando cliente"<<endl;
            return;
        }
    
        struct  sockaddr_in client_addr;
        socklen_t socklen = sizeof(client_addr);
    
        conection = accept(server, (struct sockaddr *) &client_addr, &socklen);
        if (conection < 0) {
            cout << "Error de conexión" << endl;
            return;
        }
    
        while(true) {
            recv(conection, inData, sizeof(inData), 0);
            if (inData == "$$") break;
            inter = new Interpreter(inData);
    
            int counter = 0;
            string inDataString = inData;
    
            for (int i = 0; i < inDataString.length();i++){
                if (inDataString[i]=='\n'){
                    counter++;
                }
                else if (inDataString[i]=='{'){
                    counter--;
                }
            }
    
            for (int i= 0; i<counter;i++){
                outData = inter->interpretLine();
            }
    
            char outChar[1024];
            strcpy(outChar,outData.c_str());
            send(conection, outChar, sizeof (outChar), 0);
    
        }
        close(conection);
        close(server);
    }
En este hay un ciclo While que queda a la espera de un nuevo mensaje por parte del Cliente, una vez hay información entrante la envía al intérprete, el cual luego crea su respuesta en forma de un json que se obtiene como string. Esta es luego transformada a un char para poder ser enviada por sockets.
Por el otro lado, está el cliente:

    Client::Client() {
    
        memset(&server_addr,0,sizeof(server_addr));
        server_addr.sin_family = AF_INET;
        server_addr.sin_port = htons(port);
        server_addr.sin_addr.s_addr = inet_addr(ip.c_str());
    
        if (connect(client,(struct sockaddr*)&server_addr, sizeof(server_addr))<0){
            cout<<"Error de conexión"<<endl;
        }
    }

Este queda abierto cuando se crea la instancia del Cliente, por lo que, solo solo queda utilizar el método sendData(string), para enviar la información, este mismo, devuelve del resultado del servidor en forma de string.
    
    string Client::sendData(string _outData) {
        strncpy(outData,_outData.c_str(),1024);
        send(client,outData, strlen(outData),0);
        recv(client, inData, sizeof(inData), 0);
        cout<<inData<<endl;
    
        return inData;
    }

Por último, para ejemplificar todo lo expuesto en esta sección de algoritmos, se muestra el diagrama de clases donde se puede ver de forma más clara la relación estática por parte de las clases del programa y como estas acceden a sus recursos mutuamente.

![](https://github.com/PabloNaranjo78/Proyecto_1_Datos_2/blob/master/Images/Diagrama%20de%20Clases%20Proyecto%201%20Datos%202%20(3).png)
