# Índice
---

 * [Introdução](#intro)
 * [Repositório de Código](#repo)
 * [Relatórios de Erro](#bug)
 * [Pull Requests](#pr)
 * [Redirecionador issues.nmap.org](#issues)
 * [O arquivo HACKING](#hacking)

## <a name="intro"></a>Introdução

Este arquivo serve como um complemento ao [arquivo HACKING](HACKING). Ele contém informações especificamente sobre o uso do Github pelo Nmap e como os colaboradores podem usar os serviços do Github para participar do desenvolvimento do Nmap.

## <a name="repo"></a>Repositório de Código

O repositório de código oficial ainda é o repositório Subversion em [https://svn.nmap.org/nmap](https://svn.nmap.org/nmap). O repositório do Github é sincronizado uma vez por hora. Todos os commits são feitos diretamente no Subversion, portanto o Github é um espelho somente leitura.

## <a name="bug"></a>Relatórios de Erro

O Nmap usa o Github Issues para acompanhar relatórios de erro. Certifique-se de incluir a versão do Nmap que você está usando, os passos para reproduzir o erro e uma descrição do comportamento correto esperado.

## <a name="pr"></a>Pull Requests

O Nmap aceita sua contribuição de código na forma de um Pull Request no Github. Como o repositório do Github é atualmente somente leitura, não podemos fazer o merge diretamente do PR. Em vez disso, converteremos seu PR em um patch e o aplicaremos ao repositório Subversion. Daremos os devidos créditos a você no arquivo CHANGELOG, e a mensagem do commit fará referência ao número do PR.

Como nem todos os committers do Nmap usam o Github diariamente, é útil enviar um
e-mail de notificação para [dev@nmap.org](mailto:dev@nmap.org) referenciando o PR e incluindo uma breve
descrição da funcionalidade do patch.

O uso de pull requests tem várias vantagens em relação a patches enviados por e-mail:

1. Permite que os testes de build do Travis CI sejam executados e verifiquem problemas no código.

2. A interface do Github facilita a realização de discussões encadeadas sobre as
alterações no código.

3. Referenciar contribuições pelo número do PR é mais conveniente do que rastrear pela
URL do arquivo de e-mails do [seclists.org](http://seclists.org/), especialmente quando a discussão se estende por mais de
um trimestre.

## <a name="issues"></a>Redirecionador issues.nmap.org

Por conveniência, você pode usar [issues.nmap.org](http://issues.nmap.org) para redirecionar para issues (relatórios de erro e pull requests) pelo número (por exemplo, [http://issues.nmap.org/34](http://issues.nmap.org/34)) ou para acessar a página de nova issue: [http://issues.nmap.org/new](http://issues.nmap.org/new).

## <a name="hacking"></a>O arquivo HACKING

Informações gerais sobre como contribuir com o código do Nmap e interagir com nossa comunidade de
desenvolvedores e usuários podem ser encontradas no [arquivo HACKING](HACKING). Ele descreve como começar, licenciamento, orientações de estilo e como usar a lista de discussão de desenvolvimento.
