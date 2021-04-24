## La base de todo, la lista enlazada simple

Con el fin de facilitar el manejo de datos y la amplia cantidad de atributos que debe poseer cada variable, se decidió manejar por medio de una lista enlazada simple genérica, cuyo nodo puede almacenar cualquier tipo de dato o de referencia. Esto facilita muchísimo la disposición de la memoria de forma ordenada y bastante simplificada por el hecho de trabajar sobre listas de genéricos. Además, al utilizar lista completamente personalizadas, se mejora bastante los procesos como la agregación de datos, direcciones de memoria, indicadores de referencia, niveles del código desde los que se accede, entre otros.

    template <class T>
    class Node {
    public:
        T * dir;
        bool init = false;
        string identifier;
        struct Node * next = NULL;
        ReferenceList * refs = new ReferenceList();
        T data;
        T * data_ref;
        bool ref;
    };

(Clase Nodo)

    void add(string id, T data, bool ref) {
        cout << "Agregando data" << endl;
        Node<T> * newNode = new Node<T>;
        if (this->head == NULL){
            this->head = newNode;
        }else{
            Node<T> * tmp = head;
            while(tmp->next != NULL){
                cout << "buscando..." << endl;
                tmp = tmp->next;
            }
            tmp->next = newNode;
        }

        if (!ref){
            newNode->dir = (T*)malloc(sizeof(data));
            newNode->data = data;
            * newNode->dir = newNode->data;
        }else{
            cout << "Here 2" << endl;
            newNode->dir = (T*)malloc(sizeof(data));
            newNode->data_ref = NULL;
        }
        newNode->ref = ref;
        newNode->identifier = id;
    }

(Operacion de agregacion personalizada)

