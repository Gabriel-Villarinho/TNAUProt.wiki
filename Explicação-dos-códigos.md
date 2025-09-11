# Cena Principal

## Classes

### Alien

![Alien](https://github.com/user-attachments/assets/f8689738-364e-4a44-9d3c-9e3b04fba4d4)

- Aqui estou criando os atributos da classe Alien e seu construtor para que ela possa ser utilizada em outros scripts<br>


![Alien2](https://github.com/user-attachments/assets/ebff8d75-98a3-4f9e-9664-67a3ad9d1e9a)

- Esse é o método que faz com que o alien ataque o player, ele é chamado em outro script após algumas condicionais ocorrerem

### CameraJogo


![CameraJogo](https://github.com/user-attachments/assets/f09fd92e-1550-4635-b1c7-a6a208bf99de)

- Definindo os atributos da classe CameraJogo


![CameraJogo2](https://github.com/user-attachments/assets/9fc7d791-5373-4ec1-9535-4f653e0dbf49)

- Definindo seu construtor para que possa ser usado em outros scripts

![CameraJogo3](https://github.com/user-attachments/assets/bc85c69c-24c0-4948-b605-56d0aaaaa0d3)

- Método utilizado para ativar e desativar o canva com botões referentes as câmeras do mapa e mostrar a visão da câmera selecionada e desativar a câmera principal(câmera do jogador)

![CameraJogo4](https://github.com/user-attachments/assets/6319166e-9558-4b1d-b23a-8e7c812f1ffe)

- Método utilizado para trocar a câmera que esta sendo visualizada no jogo

![CameraJogo5](https://github.com/user-attachments/assets/7af645d6-ef13-464a-9932-950c312b4b8b)

- Métodos para ativar o áudio e flash nas câmeras para atrair os aliens, esses métodos ainda não foram utilizados nessa versão do projeto

![CameraJogo6](https://github.com/user-attachments/assets/ffd872ad-52f1-4c4a-bd19-8a517efdd9ea)

- Método utilizado para a navegação das câmeras com as setas do teclado e as teclas A e D, com um intervalo para que essa navegação não ocorra a cada frame

### Personagem

![Personagem](https://github.com/user-attachments/assets/a24c60ce-ae0c-41ea-b29e-cf8f8404d058)

- Definindo os atributos da classe Personagem

![Personagem2](https://github.com/user-attachments/assets/a4c95f8a-648a-4f39-8966-1582e6bb6bd1)

- Definindo o construtor da classe

![Personagem3](https://github.com/user-attachments/assets/27ec51c2-c88a-440a-9d81-74c51b9fa82f)

- Métodos que ainda não foram utilizados ainda no projeto

## Scripts

### Porta

![Porta](https://github.com/user-attachments/assets/9d6e235b-1fec-4850-bfed-dace101d8790)

- Definindo a posição da porta aberta, porta fechada e a velocidade que a porta fecha e abre, no Start definimos que a porta está aberta

![Porta2](https://github.com/user-attachments/assets/1c60ad88-4eff-47ad-8aa4-3389ad4b25ba)

- Fazendo a porta abrir ou fechar

### ControleBotao

<img width="677" height="639" alt="image" src="https://github.com/user-attachments/assets/6bb093f0-6d95-4e78-92b6-61c69bff11d0" />


- Fazendo com que o script da porta seja acionado quando o botão for clicado

### MovimentoCam

![MovimentoCam](https://github.com/user-attachments/assets/33ed0abd-b4b9-48a5-8e43-5b1c75e037ba)

- Fazendo com que a câmera se mexa com a posição do cursor e tenha um limite para virar

### SistemaCam

![SistemaCam](https://github.com/user-attachments/assets/a217c2b0-cda3-4352-b2e1-7e4b8b154ae0)

- Definindo os valores do construtor da classe CameraJogo e desativando as câmeras do jogo e a ui das câmeras

![SistemaCam2](https://github.com/user-attachments/assets/79dfa047-5f78-48f9-9ab6-d210d6314161)

- Fazendo com que a ui das câmeras e as câmeras se ativem uma de cada vez quando o jogador clique na tecla C

![SistemaCam3](https://github.com/user-attachments/assets/45fb5560-c8ad-476c-b22e-0d20a540cb58)

- Método para que os botões da ui levem as respectivas câmeras

![SistemaCam4](https://github.com/user-attachments/assets/a3f74e6a-b919-4a52-9edc-24ab1f66444b)

- Método para que o botão da tela de Game Over reinicie o jogo

### GameMngr

![GameMngr](https://github.com/user-attachments/assets/168bb587-d486-4a30-b783-d785948bb002)

- Definido os valores para que o relógio funcione e o tempo começa a correr para que o jogador consiga vencer

![GameMngr2](https://github.com/user-attachments/assets/d0ae6e96-f082-4c38-8c1e-33f23f417f9b)

- Fazendo com que o tempo fique contando durante o decorrer da fase e verificando se o jogador venceu ou não

![GameMngr3](https://github.com/user-attachments/assets/09f7a2c7-a589-4911-b3f5-c0e6f6832736)

- Método para que o botão da tela de vitória reinicie o jogo


# Minigames 1 e 2
![Coletar_Páginas](https://github.com/user-attachments/assets/1fcf98ea-1a7c-44c7-ab73-996ddaea548c)

- Código para coletar as paginas no Minigame 1.

![Câmera_Minigames](https://github.com/user-attachments/assets/6eacdea3-36ff-4233-9676-1af14514736e)

- Código para a câmera seguir o player nos minigames.

![Movimento_Minigame1](https://github.com/user-attachments/assets/bfdceadc-335b-4d5d-a3aa-5b81aa7ccda5)

- Código de movimento no primeiro minigame.

![Trocar_Cena](https://github.com/user-attachments/assets/2f051285-eb2b-4d62-bc98-2aa7e8df6af9)

- Script para trocar as cenas.