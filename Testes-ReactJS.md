## **Tutorial sobre utilização de ferramentas de testes unitários no ReactJS**

### **Framework para testes: Mocha**

***
<p>Mocha é uma framework de teste popular para JavaScript. Ferramentas de teste tornam possível executar seus testes a partir da linha de comando. Além disso, eles garantem que toda a configuração dos testes seja configurada corretamente e que todos os arquivos de teste sejam atingidos no projeto. Por último, mas não menos importante, eles fornecem sua estrutura de testes oferecendo funções para o seu teste. Um bloco de descrição é usado para descrever um conjunto de testes (por exemplo, para um componente ou função) e um bloco é usado para o teste em si. A saída dos conjuntos de testes pode ser vista na linha de comando.<br/></p>

<p>Mais especificamente, o Mocha é uma estrutura de teste JavaScript rica em recursos em execução no Node.js e no navegador, tornando os testes assíncronos simples e funcionais. Os testes Mocha são executados em série, permitindo relatórios flexíveis e precisos, enquanto mapeiam exceções não detectadas para os casos de teste corretos. Ele é hospedado no GitHub.</p>

### **Instalação da ferramenta de testes**

***

Para instalar, use o comando:

`$ npm install mocha --save-dev`

Vamos instalar o _Expect_ , que é uma biblioteca de asserção que será utilizada para auxiliar na execução dos testes:

`$ npm install expect --save-dev`

Para executar o mocha, podemos simplesmente executar no terminal o comando:

`mocha`

Os arquivos binários ficam na pasta:

`./node_modules/mocha/bin/mocha`

Vamos criar uma pasta para manter nossos testes e vamos escrever nossos testes em um arquivo chamado _test.js_:

`$ mkdir test`

`$ cd test`

`$ touch test.js`

Em seguida, modifique o script “test” no seu _package.json_ para executar testes usando o Mocha. Aqui está como deve ser feito:

```js
/* package.json */

{
  "scripts": {
    "test": "mocha"
  }
}
```
Tudo ok até aqui. Agora, com esta configuração, você pode simplesmente executar os testes em seu projeto usando este comando simples:

`npm test`

### **Primeiro teste unitário para ReactJS**

***
Vamos escrever como exemplo um primeiro teste para um componente chamado de _Hello_ que está na pasta _src_ (_source_), comumente utilizada para guardar os aquivos fontes _.js_ :

********
```js
import React from "react";
import TestUtils from "react-addons-test-utils";
import expect from "expect";
import Hello from "../src/hello.js";

describe("<Hello />", () => {

  it("should return an h1 with 'hello' string", () => {

    const component = TestUtils.renderIntoDocument(
      <Hello />
    );

    const h1 = TestUtils.findRenderedDOMComponentWithTag(
      component, "h1"
    );

    expect(h1.textContent).toEqual("Hello");

  });

});
```






