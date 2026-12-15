# Prática do workshop de anonimato

Base: Kushantha Gunawardana, *An Ethical Guide to Cyber Anonymity* (Packt, 2022), capítulo 8.

O anonimato protege a sua identidade, não as suas ações. Faça os passos só em equipamentos e contas seus.

## Parte A: prepare o dispositivo

### 1. Confira a virtualização

Windows:

```bat
systeminfo
```

Mostra a configuração do computador. No fim, procure "Requisitos do Hyper-V".

Linux:

```bash
grep -Ec '(vmx|svm)' /proc/cpuinfo
```

Conta as linhas do processador com as marcas de virtualização da Intel (`vmx`) ou da AMD (`svm`).

**Resultado esperado:** "Sim" no Windows, ou um número maior que 0 no Linux. Se não, ative a virtualização na BIOS.

### 2. Instale um hipervisor

Use VMware Workstation Pro, VirtualBox ou Hyper-V. O Hyper-V só existe no Windows Pro, Enterprise e Education.

### 3. Crie a rede virtual

Valores do livro: rede 10.10.10.0/24, DHCP de 10.10.10.5 a 10.10.10.25, gateway 10.10.10.2.

- VMware: Edit > Virtual Network Editor > VMnet8 (NAT).
- VirtualBox:

```bash
VBoxManage natnetwork add --netname labnat --network "10.10.10.0/24" --enable --dhcp on
```

Cria a rede NAT `labnat`, na faixa 10.10.10.0/24, com DHCP ligado.

### 4. Crie a VM e confira a rede

Crie uma VM Linux ligada à rede do passo 3. O livro usa Ubuntu com disco de 40 GB. Dentro da VM:

```bash
ip -br addr
```

Lista as interfaces de rede e os IPs, uma linha por interface.

**Resultado esperado:** uma interface `UP` com IP 10.10.10.x.

### 5. Use o snapshot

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

### 6. Use um sistema de boot ao vivo (opcional)

Baixe o Tails em tails.net e grave num pendrive de 8 GB com balenaEtcher ou Rufus.

**Resultado esperado:** o computador inicia pelo pendrive e não grava nada no disco.

### 7. Ajuste o Windows 11

Em Configurações > Privacidade e segurança:

- Histórico de atividades: desligue e limpe.
- Localização: desligue, ou limite por app.
- Geral: desligue o ID de publicidade.

Em Configurações > Rede e Internet > Wi-Fi, ligue os Endereços de hardware aleatórios.

### 8. Ajuste o celular

Ative o bloqueio de tela e as atualizações. Use MAC aleatório no Wi-Fi. Desligue o Bluetooth quando não usar.

## Parte B: prepare os aplicativos

### 1. Classifique cada aplicativo

| Tipo | Exemplo | O que usar |
|---|---|---|
| Aceita anonimato | Busca, notícias | Nenhuma conta |
| Aceita pseudônimo | Fóruns, e-books | Nome inventado e e-mail temporário |
| Exige identidade real | Banco, Gov.br | Dados reais, só o mínimo |

### 2. Remova o que você não usa

Windows:

```powershell
winget list
winget uninstall --id <Id>
```

`winget list` mostra os aplicativos instalados. `winget uninstall` remove o aplicativo pelo Id da lista.

No celular: Configurações > Apps.

### 3. Limite as permissões

- Android: Configurações > Segurança e privacidade > Privacidade > Gerenciador de permissões > Local. Escolha "Permitir apenas durante o uso" ou "Não permitir".
- iPhone: Ajustes > Privacidade e Segurança > Serviços de Localização. Depois, em Rastreamento, desligue "Permitir que Apps Solicitem Rastreamento".

### 4. Desative a atividade nas contas

- Google: Gerenciar sua Conta do Google > Dados e privacidade > Configurações do histórico. Desative, ou use a exclusão automática.
- Meta: Central de Contas > Suas informações e permissões > Sua atividade fora das tecnologias da Meta > Desconectar atividade futura.

### 5. Separe a identidade

- Signal: crie um nome de usuário. Em Configurações > Privacidade > Número de telefone, escolha "Ninguém".
- Cadastros sem valor: use e-mail temporário, como temp-mail.org ou 10minutemail.com.


## Fontes

- Gunawardana, K. *An Ethical Guide to Cyber Anonymity*. Packt, 2022, capítulo 8.
- VirtualBox, VBoxManage: https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/vboxmanage-snapshot.html
- Tails, instalação: https://tails.net/install/
- Google, permissões no Android: https://support.google.com/android/answer/9431959
- Apple, rastreamento por apps: https://support.apple.com/en-kz/102420
