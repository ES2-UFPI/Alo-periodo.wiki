## **Tutorial sobre utilização de ferramentas de testes unitários no ReactJS**

### **Framework para testes: Mocha**

***
<p>Mocha é uma framework de teste popular para JavaScript. Ferramentas de teste tornam possível executar seus testes a partir da linha de comando. Além disso, eles garantem que toda a configuração dos testes seja configurada corretamente e que todos os arquivos de teste sejam atingidos no projeto. Por último, mas não menos importante, eles fornecem sua estrutura de testes oferecendo funções para o seu teste. Um bloco de descrição é usado para descrever um conjunto de testes (por exemplo, para um componente ou função) e um bloco é usado para o teste em si. A saída dos conjuntos de testes pode ser vista na linha de comando.<br/></p>

<p>Mais especificamente, o Mocha é uma estrutura de teste JavaScript rica em recursos em execução no Node.js e no navegador, tornando os testes assíncronos simples e funcionais. Os testes Mocha são executados em série, permitindo relatórios flexíveis e precisos, enquanto mapeiam exceções não detectadas para os casos de teste corretos. Ele é hospedado no GitHub.</p>

### **Instalação da ferramenta de testes**

***

Para instalar, use o comando:

`$ npm install mocha --save-dev`

Vamos instalar o _Chai_ , que é uma biblioteca de asserção que será utilizada para auxiliar na execução dos testes:

`$ npm i --save-dev chai`

Para executar o Mocha, podemos simplesmente executar no terminal o comando:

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
Vamos escrever como exemplo um primeiro teste unitário utilizando o Chai, com o estilo Expect:

********
```js
var expect = require('chai').expect;
var numbers = [1, 2, 3, 4, 5];

expect(numbers).to.be.an('array').that.includes(2);
expect(numbers).to.have.lengthOf(5);
```
********

Escrevendo o primeiro teste:

Vamos utilizar para o exemplo a função _sum()_ que possui o seguinte comportamento:

1. Pode aceitar qualquer número de argumentos

2. Requer que todos os argumentos sejam _number_ e lança um erro se algum não for um _number_

3. Calcula e retorna a soma de seus argumentos desde que todos sejam _number_

4. Retorna 0 se nenhum argumento for passado

Crie um novo arquivo _sum.js_ no diretório de test do seu projeto e inclua o seguinte trecho de código:

```js
/* test/sum.js */

var sum = require('../sum');
var expect = require('chai').expect;

describe('#sum()', function() {

  context('without arguments', function() {
    it('should return 0', function() {
      expect(sum()).to.equal(0)
    })
  })
  
  context('with number arguments', function() {
    it('should return sum of arguments', function() {
      expect(sum(1, 2, 3, 4, 5)).to.equal(15)
    })
    
    it('should return argument when only one argument is passed', function() {
      expect(sum(5)).to.equal(5)
    })
  })
  
  context('with non-number arguments', function() {
    it('should throw error', function() {
      expect(function() {
        sum(1, 2, '3', [4], 5)
      }).to.throw(TypeError, 'sum() expects only numbers.')
    })
  })
  
})
```





