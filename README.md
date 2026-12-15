# Prática do workshop de anonimato: capítulos 9 e 10

Base: Kushantha Gunawardana, *An Ethical Guide to Cyber Anonymity* (Packt, 2022), capítulos 9 e 10.

O anonimato protege a sua identidade, não as suas ações. Faça os passos só em equipamentos e contas seus.

## Parte A: capítulo 9

### 1. Instale uma extensão contra rastreamento

1. Abra privacybadger.org (ou disconnect.me) e escolha o seu navegador.
2. Clique em adicionar ao navegador e confirme.
3. Fixe o ícone da extensão na barra do navegador.
4. Abra um site de notícias.

**Resultado esperado:** o ícone mostra quantos rastreadores a extensão bloqueou no site.

### 2. Crie um e-mail temporário

Abra temp-mail.org. O site cria um endereço na hora. Use esse endereço num cadastro de teste.

**Resultado esperado:** a mensagem de ativação aparece na própria página do Temp-Mail.

### 3. Use o snapshot da VM

1. Com a VM limpa, tire um snapshot chamado `limpo`.
2. Navegue e aceite alguns cookies.
3. Reverta para `limpo`.

No VMware, use o menu VM > Snapshot. No VirtualBox, desligue a VM antes de restaurar:

```bash
VBoxManage snapshot "lab" take "limpo"
VBoxManage snapshot "lab" restore "limpo"
```

`take` salva o estado da VM `lab`. `restore` volta a VM a esse estado.

**Resultado esperado:** o navegador da VM volta sem histórico e sem cookies.

## Parte B: capítulo 10

### 4. Veja o que um site sabe de você

Abra ip.me no seu navegador de sempre.

**Resultado esperado:** o site mostra o seu IP, a cidade e o provedor.

### 5. Use o Tor Browser

1. Baixe o Tor Browser em torproject.org/download e instale.
2. Abra e clique em Conectar.
3. Abra ip.me e depois check.torproject.org.

**Resultado esperado:** o ip.me mostra outro IP e outro país. O check.torproject.org mostra "Congratulations. This browser is configured to use Tor."

### 6. Monte uma cadeia com o ProxyChains (Linux)

Aqui o Tor faz o papel do proxy da cadeia.

```bash
sudo apt install tor proxychains4
```

Instala o serviço Tor e o ProxyChains. O Tor fica escutando como proxy na porta 9050.

```bash
proxychains4 curl -s https://check.torproject.org/api/ip
```

O `proxychains4` obriga o `curl` a sair pelos proxies do arquivo `/etc/proxychains4.conf`. Esse arquivo já vem com o Tor (`socks4 127.0.0.1 9050`).

**Resultado esperado:** uma linha com `"IsTor":true` e o IP de saída do Tor. Sem o `proxychains4`, a mesma consulta mostra `"IsTor":false` e o seu IP.

Para trocar o modo, abra o arquivo com `sudo nano /etc/proxychains4.conf`. Ponha `#` antes de `strict_chain` e tire o `#` de `dynamic_chain`. Para adicionar proxies, ponha uma linha por proxy no fim do arquivo: tipo, IP e porta.

### 7. Use o Whonix no VirtualBox (opcional)

1. Baixe o arquivo `.ova` em whonix.org/wiki/Download.
2. No VirtualBox, use Arquivo > Importar Appliance e escolha o `.ova`.
3. Inicie o Whonix-Gateway e escolha Connect.
4. Inicie o Whonix-Workstation e abra ip.me no navegador.

**Resultado esperado:** o ip.me mostra um IP do Tor e não acha a sua localização.



## Fontes

- Gunawardana, K. *An Ethical Guide to Cyber Anonymity*. Packt, 2022, capítulos 9 e 10.
- Tor Browser: https://www.torproject.org/download/
- ProxyChains-NG: https://github.com/rofl0r/proxychains-ng
- Whonix: https://www.whonix.org/wiki/Download
- VirtualBox, VBoxManage snapshot: https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/vboxmanage-snapshot.html
