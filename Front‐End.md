Essa página serve como um guia sobre as funcionalidades de interface o como as implementar

***

## HTML (com React/JSX)
### O que é o React?
Para desenvolvermos de forma mais produtiva, estamos usando o React.js. É uma biblioteca de front-end que nos permite
criar componentes e desenvolver interfaces do usuário junto com Javascript, dando mais interatividade no projeto, além de outros recursos, como componentização e roteamento de páginas.

Não se assuste nesse primeiro momento, grande parte do trabalho será com o HTML padrão que conhecemos, mas escrito dentro de um arquivo `.jsx`. A seguir um exemplo prático:
### Exemplo no código
```jsx
function dizerOlaMundo() {
   alert("Olá Mundo!");
}

function PaginaTeste() {
  return (
    <div>
      <p>Meu componente com React</p>
      <a href="#">Link e outros elementos HTML funcionam normalmente!</a>
      <button onClick={dizerOlaMundo}>
         <p>Clique</p>
      </button>
    </div>
  );
}

```
### Entendendo o código
Vamos por partes, primeiramente, o arquivo é Javascript mas a partir do momento que declaramos uma função que retorna um código HTML,
nós temos um componente React. Isso significa que, as nossas páginas HTML devem ser escritas dentro de um return de um função, e assim a interface será renderizada. Todo o resto funciona da mesma forma que um HTML normal, apenas há algumas mudanças na formatação de propriedades, como `onclick` do HTML passa a ser `onClick` no JSX/React. De forma geral, a maioria das proriedades dos elementos apenas passaram a ser escritas em <em>camelCase</em>, o resto segue igual.

No exemplo a cima do código, como se trata de Javascript, declaramos uma função `dizerOlaMundo()`, que quando chamada, faz um alert no navegador. Essa função pode ser chamada no nosso componente React sendo passada no `onClick` do botão por exemplo, veja que é facilitado o processo a interatividade da interface.
***
### Referências
Recomendo alguns materiais úteis para auxiliar os estudos e desenvolvimento com a biblioteca:
- [Documentação oficial do React](https://react.dev)
- [Documentação do HTML, CSS e JS padrão MDN](https://developer.mozilla.org)
- [Playlist de videoaulas de React (Recomendo a partir da terceira aula)](https://youtube.com/playlist?list=PLnDvRpP8BneyVA0SZ2okm-QBojomniQVO&si=pXm-daaxfw3mqT8q)

## CSS
### Como estilizar CSS no projeto
A estilização com CSS no projeto funciona de duas formas, estilos da página e estilos globais (componentes, cores etc).

Por exemplo se baseando na página de login:
<img width="1422" height="716" alt="image" src="https://github.com/user-attachments/assets/cc5e24e6-3d4d-4581-94aa-a1ba35d0434c" />

Podemos ver que, existem dois tipos de estilização: por componentes e de páginas. Sendo breve, quando um componente se repete em outras páginas, ele é um componente, e deve ser estilizado no arquivo `/css/components.css`. Caso seja um ajuste de layout de uma página específica
como um painel do login, ele deve ser declarado em um estilo `[nomePagina].model.css`.
### Aplicação no código
```jsx

export function Login() {
    return (
        <section className={styles.main}> {/* ESTILO DA PÁGINA */}
            <div className={styles.painel}>
                <div className={styles.painelEsquerda}>
                   ...
                </div>
                <div className={styles.painelDireita}> {/* ESTILO DA PÁGINA */}
                    <div>
                        <div>
                            <p className="text-md font-semibold">Acesse sua conta</p> {/* ESTILO DA PÁGINA */}
                            <p className="text-sm font-light">Continue seus estudos gratuitos e acompanhe suas indicações de cursos.</p>
                        </div>
                        <form onSubmit={logar}>
                            <div className={styles.formField}>
                                <p className="font-medium">Email</p> {/* ESTILO DE COMPONENTE */}
                                <div className="input-group"> {/* ESTILO DE COMPONENTE */}
                                    <IdCard className="icon" />
                                    <input name="email" className="input" type="email" placeholder="seu.email@exemplo.com" />
                                </div>
                            </div>

                            <!-- Outros campos do formulário... -->

                            <button type="submit" className="button button-teriary"> {/* ESTILO DE COMPONENTE */}
                                <p className="text-sm font-medium">Entrar na plataforma</p>
                            </button>
                        </form>
                    </div>
                    <div className={styles.cadastroInfo}> {/* ESTILO DA PÁGINA */}
                        <p className="text-sm text-secondary-600">Ainda não tem cadastro?</p>
                        <a href="/cadastro">Crie sua conta gratuita em menos de 1 minuto</a>
                    </div>
                </div>
            </div>
        </section>
    );
}

```

Note que os estilos declarados com `className={styles.nomeClasse}`, são declarados no arquivo `.model.css`, já os estilos de componentes
são usados como classe normais CSS, declaradas no arquivo `css/components.css`.

Esse é o padrão de arquitetura para estilizações no projeto.


## Icones (Lucide)

Para manter o projeto leve e visualmente padronizado, utilizamos a biblioteca **Lucide React**. Não baixe imagens ou SVGs da internet para usar como ícones.

## 🚀 Como usar em 3 passos:

1. Acesse o site oficial do [Lucide Icons](https://lucide.dev) e pesquise pelo ícone que você precisa (ex: "user", "lock", "book").
2. Importe o ícone no topo do seu componente React.
3. Utilize como se fosse uma tag HTML.

## 📝 Exemplo Prático

```jsx
// 1. Sempre importe entre chaves no topo do arquivo
import { Mail, Lock, CheckCircle } from 'lucide-react';

export function CardExemplo() {
  return (
    <div className="card">
      {/* 2. Use a propriedade 'size' (em pixels) e 'color' (em HEX ou nome da cor) */}
      <Mail size={24} color="#3b82f6" />
      <p>E-mail enviado com sucesso!</p>
      
      {/* Você também pode aplicar classes CSS se preferir */}
      <CheckCircle size={20} className="texto-verde" />
    </div>
  );
}
```

## ⚠️ Regras Importantes:
- **Nomes em CamelCase:** No site do Lucide, o ícone se chama `book-open`. No React, nós importamos transformando em letras maiúsculas: `BookOpen`.
- **Tamanho Padrão:** Para botões e inputs, use o tamanho `20`. Para menus de navegação, use `24`.


Qualquer dúvida pode chamar no grupo do whatsapp ou presencialmente, abraços!