# OS8CH — downloads

Programa da OpenScience para a bancada de imagem com placa de 8 canais de luz,
esteiras e câmera GigE.

## Baixar

Na página [**Releases**](https://github.com/openscienceengineering/OS48CH-Releases/releases),
abra a versão mais recente e baixe, em **Assets**, o arquivo
`OS8CH_Setup_<versão>.exe`.

## Instalar (Windows 10 ou 11, 64 bits)

1. Dê dois cliques no `OS8CH_Setup_<versão>.exe`.
2. Vai aparecer **"O Windows protegeu o seu PC"**. Isso acontece porque o
   instalador não tem assinatura digital — não é vírus. Clique em
   **Mais informações** e depois em **Executar assim mesmo**.
3. Siga o assistente. O programa é instalado em `C:\OS8CH` e não pede senha
   de administrador.
4. No fim, deixe marcado **Abrir o OS8CH agora**.

## Firmware da placa

Algumas versões do OS8CH precisam de um firmware mais novo na placa de
controle. **O próprio programa avisa** quando a placa estiver com um
firmware antigo, ao conectar o equipamento.

O firmware certo vem junto com o programa. Para gravar, siga
**Gravar o firmware da placa**, no menu Iniciar (pasta OS8CH), ou o arquivo
`C:\OS8CH\firmware\GRAVAR_FIRMWARE.txt`. Os ajustes guardados na placa
(velocidades, sequência de luzes) continuam depois de gravar.

## Atualizar

Com o computador ligado à internet, o OS8CH avisa sozinho quando sai uma
versão nova, numa faixa no alto da janela: é só clicar em **Atualizar agora**.
Ele baixa, confere o arquivo e instala; o programa fecha durante a
instalação.

Para procurar na hora, clique em **Procurar atualizações**, no canto de baixo
da janela. Sem internet, nada muda: o programa funciona normalmente e só não
avisa.

Não é preciso desinstalar a versão anterior. Imagens, sessões e ajustes
continuam onde estavam.

## Voltar para uma versão anterior

Baixe o instalador da versão desejada, na página
[Releases](https://github.com/openscienceengineering/OS48CH-Releases/releases),
e rode-o por cima da atual. Se a versão anterior pedir outro firmware, o
programa avisa ao conectar.

## Se algo der errado

Fale com a OpenScience e mande os arquivos de registro do programa. Eles ficam
na pasta abaixo (cole o caminho na barra de endereço do Explorador de
Arquivos):

```
%APPDATA%\OpenScience\OS8CH
```

Mande o `os8ch.log` e, se existirem, os `os8ch.log.1` a `os8ch.log.5` — um
problema de dias atrás pode estar num deles. Se o problema foi numa
aquisição, mande também o `sessao.json` da pasta daquela aquisição.

<details>
<summary>Para a equipe de informática</summary>

- O instalador não é assinado. Cada release traz o SHA-256 do arquivo nas
  notas; para conferir: `Get-FileHash -Algorithm SHA256 OS8CH_Setup_<versão>.exe`.
- O aviso de atualização consulta
  `https://raw.githubusercontent.com/openscienceengineering/OS48CH-Releases/main/versao.json`
  com o `curl.exe` do próprio Windows (TLS do sistema). O instalador baixado
  só é executado se o SHA-256 casar com o do manifesto.
- A câmera é GigE: precisa de uma placa de rede Gigabit dedicada, na mesma
  faixa de IP da câmera.

</details>
