# Laboratório de Segurança em Python: Ransomware e Keylogger

Repositório do desafio prático da DIO sobre como funcionam malwares simples em Python e, principalmente, como a gente se protege deles no dia a dia.

Todos os scripts aqui foram feitos apenas para estudo e travados para mexer só nas pastas de teste (`lab_files/` e `lab_logs/`).

## O que tem no projeto

```text
dio-seguranca-malware-lab/
├── README.md
├── requirements.txt
├── docs/
│   └── defesa_e_mitigacao.md      # Minhas anotações sobre proteção e defesa
├── ransomware/
│   ├── lab_files/                 # Arquivos de mentira só para testar
│   ├── ransomware_lab.py          # Criptografa os arquivos de teste
│   └── descriptografar_lab.py     # Desfaz a criptografia usando a chave gerada
├── keylogger/
│   ├── keylogger_lab.py           # Captura teclas visível no terminal (fecha com ESC)
│   └── envio_controlado_lab.py    # Exemplo de envio por e-mail apontando para servidor local
└── images/                        # Prints dos testes funcionando
```

## Como rodar os testes

Eu rodei os testes no terminal do GitHub Codespaces para não precisar instalar nada direto no meu computador.

1. Instale as bibliotecas necessárias:
   ```bash
   pip install -r requirements.txt
   ```
   *(Se for testar só o ransomware na nuvem, `pip install cryptography` já resolve.)*

2. **Teste do Ransomware:**
   ```bash
   python ransomware/ransomware_lab.py
   ```
   Ele cria uma chave de teste (`chave_lab.key`), embaralha os arquivos dentro de `ransomware/lab_files/` e deixa um aviso simulado de resgate (`LEIA_ISSO_RESGATE.txt`).

   Para restaurar tudo ao normal:
   ```bash
   python ransomware/descriptografar_lab.py
   ```

3. **Teste do Keylogger:**
   ```bash
   python keylogger/keylogger_lab.py
   ```
   Enquanto o script estiver aberto no terminal, o que for digitado vai para `keylogger/lab_logs/captura_lab.txt`. Para parar, é só apertar **ESC**.

   Na parte de envio remoto, o arquivo `keylogger/envio_controlado_lab.py` mostra como o `smtplib` funciona na prática, mas deixei ele configurado para mandar apenas para um servidor local de teste (`localhost:1025`), sem colocar nenhuma senha real no código.

## O que aprendi sobre defesa

Mais detalhes estão em [docs/defesa_e_mitigacao.md](docs/defesa_e_mitigacao.md), mas o principal que tirei do laboratório foi:

- **Antivírus:** hoje não olha só se o arquivo é conhecido; se um programa começa a criptografar vários arquivos rápido ou tenta capturar teclas escondido (`.pyw`), ele já acende o alerta.
- **Backup:** ter cópia dos arquivos fora da máquina (em nuvem ou HD desconectado) tira totalmente a força de um ransomware.
- **Firewall e rede:** bloquear saídas suspeitas impede que um keylogger consiga mandar o arquivo de texto para fora.
- **Cuidado humano e MFA:** quase todo ataque começa com alguém clicando no que não deveria. Ter verificação em duas etapas ajuda a segurar a conta mesmo se a senha vazar.

## Prints dos testes

Os prints da execução estão salvos na pasta `images/`.
