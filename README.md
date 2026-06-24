O projeto foi desenvolvido utilizando:
Funções
Listas
Dicionários
Arquivos Texto (TXT)
Menus e Submenus
Busca
Filtragem
Ordenação
Redução de Dados (Reduce)
Relacionamento entre entidades


instruções de como usar o sistema:

Abrir a pasta do projeto no VS Code.
Certificar-se de que todos os arquivos .py e .txt estejam na mesma pasta.
Executar o arquivo principal:
python main.py
Utilizar o menu principal para acessar os módulos de Seleções, Jogadores e Partidas.

O sistema utiliza listas de dicionários para armazenar os dados em memória.
Exemplo de seleção:
{
    'id': 1,
    'nome': 'Brasil',
    'confederacao': 'CONMEBOL',
    'grupo': 'C',
    'ranking_fifa': 5,
    'titulos': 5
}

Exemplo de jogador:
{
    'id': 1,
    'nome': 'Vinicius Junior',
    'idade': 26,
    'posicao': 'ATA',
    'gols': 8,
    'id_selecao': 9
}

Exemplo de partida:
{
    'id': 1,
    'id_mandante': 1,
    'id_visitante': 2,
    'gols_mandante': 2,
    'gols_visitante': 0
}



O sistema é dividido em módulos: Arquivo principal (main.py) é responsável pelos menus e integração entre os módulos(selecoes.py, jogadores.py, partidas.py, selecoes.txt, jogadores.txt, partidas.txt)
