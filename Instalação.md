A instalação deste projeto é simples:

Necessita de:
* Um servidor HTTP(s), com o PHP configurado.
* O próprio PHP (deve de utilizar a versão PHP 8.3).
* O Composer (instalador de pacotes do PHP).
  * Para Windows, pode utilizar [este instalador](https://getcomposer.org/Composer-Setup.exe). Este pacote ainda não foi testado em Windows.
  * Para Linux, basta utilizar o seu instalador de pacotes base. Por exemplo, no Ubuntu utilize o seguinte comando
```
sudo apt install composer
```

## Passo 1: Extrair os ficheiros
### Utilizando o Git:
O Git é o gestor de repositórios utilizado pelo FormFill. Caso o tenha instalado, utilize o seguinte comando para extrair o FormFill.

```
git clone https://github.com/marpisco/FormFill.git
```

Coloque a pasta clonada do repositório no respectivo local do servidor HTTP.

### Utilizando o zip 'main' do GitHub:
Descarregue o [arquivo zipado](https://github.com/marpisco/FormFill/archive/refs/heads/main.zip), e extrair-lo para uma pasta.

## Passo 2: Ativar o acesso administrativo pela primeira vez
Para ativar o acesso administrativo, inicie sessão no FormFill pela primeira vez com as suas credenciais do GIAE AEJICS, para as respectivas bases de dados serem criadas.

Agora, no Terminal, siga os seguintes passos:
```
marco@LAPTOP-TTPP27G1:/opt/formfill$ php -a
Interactive shell

php > $db = new SQLite3('db.sqlite3');
php > $db->query("INSERT INTO admins (id, atividade) VALUES ('o_seu_id', true)");
php >
```

Agora, deve de ter acesso ao novo menu na sua área de "Painel Administrativo".

Parabéns! Agora tem o FormFill instalado e ativado com sucesso!