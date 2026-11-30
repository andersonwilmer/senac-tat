# Java - Agenda: Exclusão e Publicação

> **Data:** 27 de novembro de 2026

Finalizando as operações CRUD da Agenda com a exclusão de contatos e aprendendo a preparar o projeto para distribuição.

---

## Implementando a exclusão de contatos (CRUD Delete)

Para finalizar as operações CRUD da Agenda, foi implementada a exclusão de contatos já cadastrados.

### Método `excluir()` - ContatoController

Na classe `ContatoController.java`, foi criado o método `excluir()` logo depois do método `editar()`, dando continuidade às operações CRUD.

```java
// CRUD Delete ===========
public boolean excluir(int idContato) throws SQLException {
    // Se o usuário não buscou antes o contato e não tem o idContato
    if (idContato <= 0) {
        throw new IllegalArgumentException("Busque um contato antes de excluir");
    }
    return contatoDAO.excluir(idContato);
}
// Fim CRUD Delete =======
```

**Entendendo o método:**

- `public boolean excluir(int idContato)`: recebe o ID do contato que será excluído e retorna um valor booleano indicando o resultado da operação.
- `idContato <= 0`: verifica se foi informado um ID válido.
- `throw new IllegalArgumentException(...)`: interrompe a execução caso o ID seja inválido.
- `contatoDAO.excluir(idContato)`: encaminha o ID para o DAO, responsável por executar a exclusão no banco de dados.

### Método `excluir()` - ContatoDAO

Na classe `ContatoDAO.java`, foi criado o método `excluir()` logo depois do método `editar()`, dando continuidade às operações CRUD.

```java
// CRUD Delete ===========
public boolean excluir(int idContato) throws SQLException {
    String sql = "delete from contato where idContato = ?";

    // Instanciando (criando) o objeto fabrica
    ConnectionFactory fabrica = new ConnectionFactory();

    // Executando JDBC Connection e PreparedStatement
    try (Connection con = fabrica.conectar();
         PreparedStatement comando = con.prepareStatement(sql)) {

        // Substituindo o ? pelo idContato recebido do formulário
        comando.setInt(1, idContato);

        // Executa o comando e verifica se algum registro foi afetado
        return comando.executeUpdate() > 0;
    }
}
// Fim CRUD Delete =======
```

**Entendendo o método:**

- `DELETE FROM contato WHERE idContato = ?`: comando SQL que exclui o contato com o ID informado.
- `ConnectionFactory`: cria a conexão com o banco de dados.
- `PreparedStatement`: prepara o comando SQL, permitindo substituir o `?` pelo ID recebido.
- `comando.setInt(1, idContato)`: informa o ID que será utilizado na consulta.
- `comando.executeUpdate() > 0`: executa a exclusão e retorna `true` se pelo menos um registro foi afetado, ou `false` caso contrário.

### Evento do botão Excluir - Agenda

Na classe `Agenda.java`, dentro do construtor, foi adicionado o evento ao botão `btnExcluir`, chamando o método `excluirContato()` quando o usuário clicar nele.

```java
// Evento do botão excluir
btnExcluir.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        excluirContato();
    }
});
```

### Método `excluirContato()` - Agenda

Na classe `Agenda.java`, fora do construtor e logo depois do método `editarContato()`, foi criado o método `excluirContato()`.

```java
// CRUD Delete ==================
private void excluirContato() {
    if (txtId.getText().trim().isEmpty()) {
        throw new IllegalArgumentException("Busque um contato antes de excluir.");
    }

    // Obtém o ID do contato e converte para inteiro
    int idContato = Integer.parseInt(txtId.getText());

    try {
        // Confirma a exclusão
        int resposta = JOptionPane.showConfirmDialog(
                this,
                "Deseja realmente excluir este contato?",
                "Confirmar exclusão.",
                JOptionPane.YES_NO_OPTION,
                JOptionPane.WARNING_MESSAGE
        );

        if (resposta == JOptionPane.YES_OPTION) {
            boolean excluido = contatoController.excluir(idContato);

            if (excluido == true) {
                limpar();

                JOptionPane.showMessageDialog(
                        this,
                        "Contato excluído com sucesso!",
                        "Agenda de contatos",
                        JOptionPane.INFORMATION_MESSAGE
                );
            } else {
                JOptionPane.showMessageDialog(
                        this,
                        "Contato não encontrado para exclusão!",
                        "Erro ao excluir contato",
                        JOptionPane.WARNING_MESSAGE
                );
            }
        }

    } catch (IllegalArgumentException e) {
        // Exceções referentes ao Controller
        JOptionPane.showMessageDialog(
                this,
                e.getMessage(),
                "Atenção",
                JOptionPane.WARNING_MESSAGE
        );
    } catch (SQLException e) {
        // Exceções referentes ao banco de dados
        JOptionPane.showMessageDialog(
                this,
                "Erro ao excluir contato.\n" + e.getMessage(),
                "Erro no banco de dados",
                JOptionPane.ERROR_MESSAGE
        );
    }
}
// Fim CRUD Delete ==============
```

**Entendendo o método:**

- `txtId.getText()`: obtém o ID do contato exibido no formulário.
- `Integer.parseInt()`: converte o ID de texto para inteiro.
- `JOptionPane.showConfirmDialog()`: exibe uma janela para confirmar a exclusão.
- `JOptionPane.YES_OPTION`: verifica se o usuário confirmou a operação.
- `contatoController.excluir(idContato)`: encaminha o ID ao Controller para realizar a exclusão.
- `limpar()`: limpa os campos do formulário após a exclusão bem-sucedida.
- `JOptionPane.showMessageDialog()`: apresenta mensagens informando o resultado da operação.
- Os blocos `catch` tratam erros de validação e problemas na comunicação com o banco de dados.

---

## Publicando o projeto Agenda

Após finalizar as operações CRUD, começamos a preparar o projeto Agenda para distribuição.

### 1. Configurando o GUI Designer

No IntelliJ IDEA, acessamos:

`Settings → Editor → GUI Designer`

Na opção **Generate GUI into**, alteramos de:

- `Binary class files`

Para:

- `Java source code on compilation`

Essa configuração permite que o IntelliJ gere o código-fonte Java correspondente à interface gráfica durante a compilação do projeto.

### 2. Configurando o pom.xml

No arquivo `pom.xml`, adicionamos duas configurações para preparar o projeto para distribuição.

**Dependência forms_rt**

Dentro da tag `<dependencies>`, adicionamos:

```xml
<!-- Source: https://mvnrepository.com/artifact/com.intellij/forms_rt -->
<dependency>
    <groupId>com.intellij</groupId>
    <artifactId>forms_rt</artifactId>
    <version>7.0.3</version>
    <scope>compile</scope>
</dependency>
```

Essa dependência fornece o suporte necessário para executar os componentes utilizados pelo GUI Designer do IntelliJ IDEA.

**Plugin Maven Shade**

Fora da tag `<dependencies>`, mas ainda dentro de `<project>`, adicionamos a configuração `<build>`:

```xml
<!-- Build (distribuição do projeto) -->
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.6.2</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <transformers>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                <mainClass>Main</mainClass>
                            </transformer>
                        </transformers>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

O Maven Shade Plugin reúne as dependências necessárias no pacote JAR e configura a classe principal (`Main`) para iniciar a aplicação.

### 3. Gerando o código do formulário

Após configurar o `pom.xml`, precisamos gerar o código Java correspondente ao formulário criado pelo GUI Designer.

No IntelliJ IDEA, acessamos:

`Menu principal > Build > Build Project`

Após a compilação, o IntelliJ gera automaticamente alguns métodos dentro da classe `Agenda.java`, como:

- `$$$setupUI$$$()`
- `$$$getFont$$$()`
- `$$$getRootComponent$$$()`

Esses métodos são responsáveis pela configuração e inicialização dos componentes da interface gráfica.

**Atenção:** o código gerado contém avisos como `DO NOT EDIT OR ADD ANY CODE HERE!`. Portanto, não devemos alterar manualmente esses métodos, pois são controlados pelo GUI Designer.

### 4. Gerando o pacote com Maven

No IntelliJ IDEA, abrimos a aba **Maven** e acessamos a seção **Lifecycle**.

Executamos as seguintes etapas, nesta ordem:

1. `clean` - remove os arquivos gerados em compilações anteriores.
2. `package` - compila o projeto e gera o pacote JAR. Nessa etapa, o Maven Shade Plugin também é executado.
3. `install` - instala o pacote gerado no repositório local do Maven.

Após a execução, os arquivos gerados ficam disponíveis na pasta `target` do projeto.

**Observação:** além do arquivo JAR, precisamos manter junto à distribuição o arquivo `Agenda - config db.properties`, utilizado para armazenar as configurações de conexão com o banco de dados.

### 5. Distribuindo o projeto

Após executar as etapas do Maven, acessamos a pasta `target`, onde foi gerado o pacote: `Agenda-1.0-SNAPSHOT`

![Arquivos gerados pelo Maven na pasta target](Imagens/26-pacote-target.png)

Esse pacote já pode ser distribuído. Porém, é importante não esquecer de incluir também a pasta `Agenda`, localizada na conta do usuário, que contém o arquivo de configuração `config/db.properties`.

**Observação:** o professor também mencionou pesquisar sobre o **JPackage**, ferramenta do Java que permite criar pacotes de distribuição e instaladores, como alternativa ao Inno Setup.
