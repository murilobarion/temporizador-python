# Temporizador de Contagem Regressiva em Python
## Descrição
Este projeto consiste em um script de temporizador de contagem regressiva, desenvolvido em Python para ser executado via linha de comando (CLI). O usuário fornece um tempo total em segundos, e a aplicação exibe o tempo restante no formato MM:SS, atualizando a cada segundo até que o tempo se esgote.

## Funcionalidades
Contagem Regressiva: Inicia uma contagem regressiva a partir de um valor em segundos fornecido pelo usuário.

Exibição Formatada: O tempo restante é exibido no formato de minutos e segundos (MM:SS), com preenchimento de zero para valores menores que 10.

Atualização em Tempo Real: A tela do terminal é limpa a cada segundo, criando um efeito de atualização do tempo em um único local.

Notificação de Conclusão: Uma mensagem "TEMPO ESGOTADO!" é exibida ao final da contagem.

## Nota de Compatibilidade
O script utiliza o comando os.system('cls') para limpar a tela do terminal, que é o padrão para o sistema operacional Windows. Para executar em sistemas baseados em Unix (como Linux ou macOS), pode ser necessário alterar esta linha no código para os.system('clear') para que a funcionalidade de limpeza de tela funcione corretamente.

## Dependências
Este projeto não requer a instalação de nenhuma biblioteca externa, pois utiliza apenas os módulos time e os, que são parte da biblioteca padrão do Python.
