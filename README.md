Projeto: Sistema Inteligente de Irrigação

Descrição

Este projeto simula um sistema que monitora a umidade do solo e informa quando a plantação precisa ser irrigada. O objetivo é evitar desperdício de água e contribuir para uma produção agrícola mais sustentável.

Objetivos

* Economizar água.
* Melhorar a produção agrícola.
* Incentivar o uso da tecnologia no campo.
* Promover a sustentabilidade.

Tecnologias Utilizadas

* HTML
* CSS
* JavaScript

Código HTML<!DOCTYPE html>
<html>
<head>
    <title>Agrinho 2026</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>🌱 Agro Forte, Futuro Sustentável</h1>
        <p>Monitoramento Inteligente da Umidade do Solo</p>

        <button onclick="verificarSolo()">
            Verificar Umidade
        </button>

        <h2 id="resultado"></h2>
    </div>

    <script src="script.js"></script>
</body>
</html>body{
    font-family: Arial, sans-serif;
    background: #dff5df;
    text-align: center;
}

.container{
    margin-top: 100px;
}

button{
    background: green;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 10px;
    cursor: pointer;
}

button:hover{
    background: darkgreen;
}function verificarSolo(){

    let umidade = Math.floor(Math.random() * 100);

    if(umidade < 40){
        document.getElementById("resultado").innerHTML =
        "⚠️ Solo seco (" + umidade + "%). Ligue a irrigação!";
    }
    else{
        document.getElementById("resultado").innerHTML =
        "✅ Solo úmido (" + umidade + "%). Não é necessário irrigar.";
    }
}Conclusão

Este projeto demonstra como a tecnologia pode auxiliar os agricultores na tomada de decisões, reduzindo o desperdício de água e contribuindo para um futuro mais sustentável. A utilização de sistemas inteligentes no campo fortalece o agronegócio e ajuda a preservar os recursos naturais para as próximas gerações.
Estrutura para o GitHub
agrinho-2026/
│
├── index.html
├── style.css
├── script.js
└── README.md
README.md para o GitHub

🌱 Agro Forte, Futuro Sustentável

Este projeto foi desenvolvido para o Concurso Agrinho 2026 com o objetivo de demonstrar como a tecnologia pode contribuir para uma agricultura mais sustentável.

A aplicação simula um sistema de monitoramento da umidade do solo, auxiliando agricultores na tomada de decisões sobre irrigação.

Benefícios

✅ Economia de água

✅ Maior produtividade agrícola

✅ Uso consciente dos recursos naturais

✅ Incentivo à inovação tecnológica no campo

✅ Sustentabilidade ambiental

Como utilizar

1. Abra o arquivo index.html.
2. Clique em Verificar Umidade.
3. O sistema exibirá uma leitura simulada da umidade do solo.
4. Analise a recomendação apresentada.

⸻

Conclusão

A tecnologia é uma grande aliada do campo. Ferramentas digitais permitem que os produtores utilizem os recursos naturais de forma mais eficiente, garantindo produtividade e preservação ambiental. O projeto “Agro Forte, Futuro Sustentável” demonstra que pequenas soluções tecnológicas podem gerar grandes impactos positivos para a agricultura e para o futuro do planeta. 🌎🌱
