Documentação detalhada sobre a instalação do ambiente de desenvolvimento e suas especificidades.
## Configuração do ambiente
1. Baixar e instalar o python:
   * Windows: acesse a página do [python](https://www.python.org/downloads/)
   * Linux:  ```$ sudo apt-get install python3-pip```

2. Clonar o projeto: ```$ git clone https://github.com/sandersonraul/FoodGS-Service ```

3. Instalar as dependências do projeto:
   *  ```$ pip install -r requirements.txt ```

4. Configurar o arquivo .env com as variáveis de ambiente:
   * Acesso ao banco: ``` DATABASE_URL=postgresql://user:password@localhost:5432/databaseName ```
   * Secret para geração do token: ```SECRET=anything```

5. Para rodar o projeto é necessário executar o seguinte comando:
   * ```$ python app.py ``` 