Algoritmo "concluir tarefa"
    
    início 
       Declarar NomeProcurado como texto
       Declarar encontrada como lógico
       Definir encontrada como falso

       Escrever "digite o nome da tarefa que deseja concluir:"
       Ler nomeProcurado
       
       Para cada tarefa na lista de tarefas
              Se tarefa.nome = nomeProcurado Então
                Definir tarefa.estado como "concluída"
                Definir encontrada como verdadeiro
             FimSe
        FimPara

    Se encontrada = verdadeiro Então
        Escrever "Tarefa concluída com sucesso!"
    Senão
        Escrever "Tarefa não encontrada."
    FimSe

FimAlgoritmo