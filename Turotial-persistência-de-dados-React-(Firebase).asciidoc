## Tutorial sobre utilização do Firebase com o React

### Configurando o Firebase

Antes de introduzir e utilizar o Firebase, devemos criar um novo projeto em _console_ Firebase:

_https://console.firebase.google.com/_

Após esse passo, devemos integrar o banco no projeto Web, no link "_add firebase to your web app_", onde receberemos um script para a configuração no projeto;

Agora, devemos realizar a instalação dos pacotes do Firebase com o comando:


`npm install firebase`


No projeto, para fins de uma melhor organização, vamos criar uma nova pasta para guardar os scripts necessário;
Nela, criamos um novo arquivo _JavaScript_ e adicionaremos o código de inicialização:



  `var config = {`
    `apiKey: "AIzaSyCu6yHfSPtDhKSIhsD5JV7T8oXk3mD8s3Q",`
    `authDomain: "alo-periodo-849f3.firebaseapp.com",`
    `databaseURL: "https://alo-periodo-849f3.firebaseio.com",`
    `projectId: "alo-periodo-849f3",`
    `storageBucket: "alo-periodo-849f3.appspot.com",`
    `messagingSenderId: "1096022847812"`
  `};`
  
  `firebase.initializeApp(config);`



Tudo ok até aqui...


Agora, vamos importar as bibliotecas necessárias para controle do banco de dados:



`import firebase from 'firebase'`



como não precisaremos de toda a biblioteca, podemos importar apenas o suficiente:



`import firebase from 'firebase/app'`



Importar a base de dados:



`import 'firebase/firestore'`



Importar os dados necessários para realizar a autenticação:



import 'firebase/auth'



Terminado os imports, temos que definir no projeto as configurações usando o seguinte código:



`firebase.firestore().settings({ timestampsInSnapshots: true });`



No exemplo, usaremos o _Redux_, uma biblioteca que gerencia os estados da aplicação, facilitando uma melhor gerência dos dados e manipulação do banco de dados.
Então, para isso, vamos instalar o _React-Redux-Firebase_ e o _Redux-Firestore_:



`npm install react-redux-firebase redux-firestore`



Depois de terminada a instalação dos pacotes, vamos integrá-los ao projeto no script referente ao _index.js_ (arquivo tipicamente utilizado nos projetos com _JavaScript_)


Primeiro, importamos as bibliotecas que foram instaladas:



`import { getFirestore } from 'redux-firestore'`
`import { getFirebase } from 'react-redux-firebase'`



Agora, passamos como argumento da variável responsável pelo controle do banco, como por exemplo:



`const store = createStore(rootReducer, applyMiddleware(thunk.withExtraArgument({ getFirebase, getFirestore })))`



Por fim, na classe de criação do arquivo para envio ao banco, finalizamos adicionando o código:



`export const createFile = (file) => {`
    `return (dispatch, getState, { getFirebase, getFirestore }) => {`
        `dispatch({ type: 'CREATE_FILE', file });`
    `}`
`}`



Passando os mesmos argumento como retorno (_getFirebase_ e _getFirestore_).
O dispatcher voltará um tipo 'CREATE_FILE' que quando for recebido, adicionará o arquivo ao banco.
Vemos a seguir a definição na classe de criação do arquivo, como exemplo:



`export const createFile = (file) => {`
    `return (dispatch, getState, { getFirebase, getFirestore }) => {`

        `const firestore = getFirestore();`
        `firestore.collection('files').add({`

            `...file,`
            `authorFirstName: 'Mateus',`
            `authorLastName: 'Tito',`
            `authorId: 202020,`
            `createdAt: new Date()`

        `}).then(() => {`
            `dispatch({ type: 'CREATE_FILE', file });  `
        `})`
    `}`
`}`



Agora, temos arquivos sendo atualizados no banco de dados quando forem criados :)