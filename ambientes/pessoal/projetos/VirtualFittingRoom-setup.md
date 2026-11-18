# Setup local: VirtualFittingRoom
verificado em: 2026-10-29

## TL;DR
- Tudo o que precisa ser baixado/instalado para rodar o projeto localmente (front React, tratamento de imagens em C#, API e ferramentas do manequim 3D).
- MANTER ATUALIZADO: toda dependencia, ferramenta ou passo adicionado ou removido no projeto (front, back-end, API, ferramentas) deve ser refletido aqui no mesmo chat da alteracao, com registro no historico no fim do arquivo.
- Escopo atual: repositorios `VirtualFittingRoom` (branch `feature/initial-setup`) e `VirtualFittingRoomAPI` (branch `feature/initial-setup`).
- Comandos em PowerShell, no Windows.
- O bloco unico da secao 0 deve ser atualizado junto com as demais secoes.

## 0. Todos os comandos em ordem (bloco unico)
Rodar em um PowerShell como administrador. Antes, trocar o valor de `$connectionString` pela connection string do LocalDB (nao versionar o valor real). Os detalhes de cada passo estao nas secoes 1 a 6.

```powershell
# 0. Variables
$repos = "$env:USERPROFILE\source\repos"
$connectionString = '<your-localdb-connection-string>'

# 1. Machine tools (global install)
winget install --id Git.Git -e
winget install --id Microsoft.DotNet.SDK.10 -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id BlenderFoundation.Blender -e
# MPFB2 (MakeHuman for Blender): install inside Blender > Edit > Preferences > Get Extensions (section 6)
# SQL Server LocalDB: installed with Visual Studio (ASP.NET workload) or SQL Server Express (LocalDB option)

# Reload PATH in this session (avoids reopening the terminal)
$env:Path = [Environment]::GetEnvironmentVariable('Path', 'Machine') + ';' + [Environment]::GetEnvironmentVariable('Path', 'User')

# Check versions
git --version; dotnet --version; node -v; npm -v; sqllocaldb info

# 2. Clone repositories (skipped if they already exist)
Set-Location $repos
if (-not (Test-Path "$repos\VirtualFittingRoom")) { git clone -b feature/initial-setup https://github.com/Jlyonea/VirtualFittingRoom.git }
if (-not (Test-Path "$repos\VirtualFittingRoomAPI")) { git clone -b feature/initial-setup https://github.com/Jlyonea/VirtualFittingRoomAPI.git }

# 3. VirtualFittingRoom: image processing (C#)
Set-Location "$repos\VirtualFittingRoom"
dotnet restore VirtualFittingRoom.slnx
dotnet build VirtualFittingRoom.slnx
dotnet test tests/VirtualFittingRoom.Application.Tests
# Put the test images in tools/VirtualFittingRoom.ImageProcessor/SampleImages before running the line below
dotnet run --project tools/VirtualFittingRoom.ImageProcessor

# 4. VirtualFittingRoom: React front-end
Set-Location "$repos\VirtualFittingRoom\src\virtual-fitting-room-web"
npm install
npm test
npm run build

# 5. VirtualFittingRoomAPI
Set-Location "$repos\VirtualFittingRoomAPI"
sqllocaldb start MSSQLLocalDB
dotnet restore VirtualFittingRoomAPI.slnx
dotnet build VirtualFittingRoomAPI.slnx
dotnet user-secrets set "ConnectionStrings:VirtualFittingRoom" $connectionString --project src/VirtualFittingRoomAPI.Host
dotnet test tests/VirtualFittingRoomAPI.Tests
# Only when the API has migrations:
# dotnet tool install --global dotnet-ef
# dotnet ef database update --project src/VirtualFittingRoomAPI.Common --startup-project src/VirtualFittingRoomAPI.Host

# 6. Run: API in a new window, front-end in this one
Start-Process powershell -WorkingDirectory "$repos\VirtualFittingRoomAPI" -ArgumentList '-NoExit', '-Command', 'dotnet run --project src/VirtualFittingRoomAPI.Host'
Set-Location "$repos\VirtualFittingRoom\src\virtual-fitting-room-web"
npm run dev
```

## 1. Ferramentas da maquina (instalacao global)
Instalar como administrador. Depois, fechar e abrir o terminal.

| Ferramenta | Versao | Para que serve | Comando |
|---|---|---|---|
| Git | atual | Clonar os repositorios | `winget install --id Git.Git -e` |
| .NET SDK | 10 | Tratamento de imagens (`VirtualFittingRoom.Application`), ferramenta `ImageProcessor` e API | `winget install --id Microsoft.DotNet.SDK.10 -e` |
| Node.js | LTS (minimo 20.19 ou 22.12, exigido pelo Vite 7) | Front-end React | `winget install --id OpenJS.NodeJS.LTS -e` |
| Blender | atual | Gerar os `.glb` do manequim e dos moldes de roupa (Fase 2) | `winget install --id BlenderFoundation.Blender -e` |
| MPFB2 (MakeHuman para Blender) | atual (extensao do Blender 4.2+) | Gerar os manequins feminino e masculino com shape keys (peito, cintura, quadril) | Dentro do Blender: Edit > Preferences > Get Extensions > buscar "MPFB" > Install (secao 6) |
| SQL Server LocalDB | vem com o Visual Studio (workload ASP.NET) ou com o instalador do SQL Server Express (opcao LocalDB) | Banco da API e testes de integracao | - |
| dotnet-ef | compativel com EF Core 10 | Criar/aplicar migrations da API (so quando houver migrations) | `dotnet tool install --global dotnet-ef` |

Conferir:
```powershell
git --version; dotnet --version; node -v; npm -v; sqllocaldb info
```

## 2. Clonar os repositorios
```powershell
cd $env:USERPROFILE\source\repos
git clone https://github.com/Jlyonea/VirtualFittingRoom.git
git clone https://github.com/Jlyonea/VirtualFittingRoomAPI.git
cd VirtualFittingRoom; git checkout feature/initial-setup; cd ..
cd VirtualFittingRoomAPI; git checkout feature/initial-setup; cd ..
```

## 3. VirtualFittingRoom: tratamento de imagens (C#)
Pacotes NuGet (baixados pelo `dotnet restore`):
- `VirtualFittingRoom.Application`: `SkiaSharp` 3.119.0, `Microsoft.Extensions.DependencyInjection.Abstractions` 10.0.0.
- `tools/VirtualFittingRoom.ImageProcessor`: `Microsoft.Extensions.DependencyInjection` 10.0.0.
- `tests/VirtualFittingRoom.Application.Tests`: `xunit` 2.9.3, `xunit.runner.visualstudio` 3.1.4, `NSubstitute` 5.3.0, `Microsoft.NET.Test.Sdk` 17.14.1, `coverlet.collector` 6.0.4.

```powershell
cd $env:USERPROFILE\source\repos\VirtualFittingRoom
dotnet restore VirtualFittingRoom.slnx
dotnet build VirtualFittingRoom.slnx
dotnet test tests/VirtualFittingRoom.Application.Tests
```

Observacoes:
- O SkiaSharp traz as bibliotecas nativas do Windows. Em Linux seria preciso o pacote `SkiaSharp.NativeAssets.Linux`.
- Imagens de teste NAO estao no repositorio: baixar manualmente (camiseta oversized PNG transparente do pngtree e camiseta New Era vinho JPG) e colocar em `tools/VirtualFittingRoom.ImageProcessor/SampleImages`.

Processar as imagens (saida PNG + `.landmarks.json` em `ProcessedImages`):
```powershell
dotnet run --project tools/VirtualFittingRoom.ImageProcessor
```

## 4. VirtualFittingRoom: front-end React
Pacotes npm (baixados pelo `npm install`):
- Dependencias: `react` e `react-dom` ^19.1.0, `three` ^0.178.0, `@react-three/fiber` ^9.2.0, `@react-three/drei` ^10.5.0.
- Desenvolvimento: `vite` ^7.0.0, `@vitejs/plugin-react` ^5.0.0, `typescript` ^5.8.3, `vitest` ^3.2.4, `jsdom` ^26.1.0, `@testing-library/react` ^16.3.0, `@testing-library/dom` ^10.4.0, `@testing-library/jest-dom` ^6.6.3, `@testing-library/user-event` ^14.6.1, `@types/react` ^19.1.8, `@types/react-dom` ^19.1.6, `@types/three` ^0.178.0.

```powershell
cd $env:USERPROFILE\source\repos\VirtualFittingRoom\src\virtual-fitting-room-web
npm install
npm test
npm run build
npm run dev
```

Observacao: usar `npm install` (e nao `npm ci`) enquanto o `package-lock.json` nao estiver versionado; depois do primeiro install, commitar o lock.

## 5. VirtualFittingRoomAPI
Pacotes NuGet (baixados pelo `dotnet restore`):
- `Common`: `Microsoft.EntityFrameworkCore.SqlServer` 10.0.0, `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 10.0.0, `FluentValidation.DependencyInjectionExtensions` 12.0.0.
- `Auth`: `Microsoft.AspNetCore.Authentication.JwtBearer` 10.0.0.
- `Host`: `Swashbuckle.AspNetCore` 9.0.4, `Microsoft.EntityFrameworkCore.Design` 10.0.0.
- `tests/VirtualFittingRoomAPI.Tests`: `xunit` 2.9.3, `xunit.runner.visualstudio` 3.1.4, `NSubstitute` 5.3.0, `Microsoft.NET.Test.Sdk` 17.14.1, `coverlet.collector` 6.0.4.

```powershell
cd $env:USERPROFILE\source\repos\VirtualFittingRoomAPI
dotnet restore VirtualFittingRoomAPI.slnx
dotnet build VirtualFittingRoomAPI.slnx
dotnet user-secrets set "ConnectionStrings:VirtualFittingRoom" "<connection-string-do-LocalDB>" --project src/VirtualFittingRoomAPI.Host
dotnet test tests/VirtualFittingRoomAPI.Tests
dotnet run --project src/VirtualFittingRoomAPI.Host
```

Observacoes:
- A connection string fica somente no user-secrets (nunca em `appsettings*.json`); sem ela a API nao sobe.
- Ainda nao ha migrations; quando houver, aplicar com `dotnet ef database update --project src/VirtualFittingRoomAPI.Common --startup-project src/VirtualFittingRoomAPI.Host`.

## 6. Manequim 3D (Fase 2)
Resultado esperado: dois arquivos em `src/virtual-fitting-room-web/public/models/` (`mannequin-female.glb` e `mannequin-male.glb`), cada um com 6 shape keys (`chest_incr`, `chest_decr`, `waist_incr`, `waist_decr`, `hip_incr`, `hip_decr`) e um `.measurements.json` gerado pelo script de medicao. A altura NAO tem shape key: o front escala o modelo inteiro. Os nomes de menus do MPFB podem variar um pouco entre versoes; se algo nao bater, anote o que apareceu.

### 6.1 Instalar o MPFB2
1. Abrir o Blender (4.2 ou superior).
2. Edit > Preferences > Get Extensions; se pedir, clicar em "Allow Online Access".
3. Buscar "MPFB" e clicar em Install.
4. No 3D Viewport, apertar `N`: deve aparecer a aba "MPFB" na barra lateral.

### 6.2 Criar o corpo base (repetir para feminino e masculino)
1. File > New > General; apagar o cubo, a camera e a luz (selecionar tudo com `A` e apertar `X`).
2. Aba MPFB > New human > From scratch: gender `0` (feminino) ou `1` (masculino); manter os outros valores padrao (idade, musculo, peso, proporcoes). Sem rig, sem roupa, sem cabelo.
3. Clicar em Create human.
4. Aba MPFB > Operations > Basemesh: usar "Bake shapekeys" (grava o corpo atual na malha) e "Delete helpers" (remove a geometria auxiliar). Conferir em Modifier Properties (icone de chave inglesa) que nao sobrou nenhum modificador; se sobrar (ex.: Mask), remover.
5. Renomear o objeto para `Mannequin`.

### 6.3 Criar as 6 shape keys
Para cada shape key da tabela abaixo:
1. Criar um segundo humano igual ao da 6.2 (mesmo gender e mesmos valores), mas, na aba MPFB > Model > Measure, colocar so o alvo indicado no valor indicado.
2. No segundo humano, repetir "Bake shapekeys" e "Delete helpers" (a malha precisa ter o mesmo numero de vertices do `Mannequin`).
3. Selecionar o segundo humano, depois `Ctrl` + clique no `Mannequin` (ele precisa ficar como ativo).
4. Object Data Properties (icone de triangulo verde) > Shape Keys > seta para baixo > Join as Shapes.
5. Renomear a shape key nova com o nome da tabela e apagar o segundo humano.

| Shape key | Alvo no MPFB (Model > Measure) | Valor |
|---|---|---|
| `chest_incr` | bust circumference | `1.0` (maximo para mais) |
| `chest_decr` | bust circumference | `-1.0` (maximo para menos) |
| `waist_incr` | waist circumference | `1.0` |
| `waist_decr` | waist circumference | `-1.0` |
| `hip_incr` | hips circumference | `1.0` |
| `hip_decr` | hips circumference | `-1.0` |

No fim, o `Mannequin` deve ter `Basis` + as 6 shape keys, todas com valor `0`.

### 6.4 Exportar o `.glb`
1. Selecionar so o `Mannequin`.
2. File > Export > glTF 2.0 (.glb/.gltf), com:
   - Format: glTF Binary (.glb);
   - Include: Limit to > Selected Objects;
   - Mesh: Apply Modifiers DESMARCADO (se marcado, as shape keys sao perdidas);
   - Data > Shape Keys: MARCADO; Shape Key Normals: MARCADO;
   - Animation: DESMARCADO.
3. Salvar como `src/virtual-fitting-room-web/public/models/mannequin-female.glb` (ou `mannequin-male.glb`).
4. Salvar tambem o `.blend` fora do repositorio (para editar depois).

### 6.5 Medir os manequins (script do repositorio)
O script `tools/blender/measure_mannequin.py` roda dentro do Blender (o Python ja vem com ele; nada a instalar). Ele mede altura, peito, cintura e quadril do `Basis` e de cada shape key e grava `<modelo>.measurements.json` ao lado do `.glb`. O front usa esses valores para calibrar as shape keys.

```powershell
Set-Location "$env:USERPROFILE\source\repos\VirtualFittingRoom"
$blender = (Get-ChildItem 'C:\Program Files\Blender Foundation' -Recurse -Filter blender.exe | Select-Object -First 1).FullName
& $blender --background --factory-startup --python tools/blender/measure_mannequin.py -- src/virtual-fitting-room-web/public/models/mannequin-female.glb
& $blender --background --factory-startup --python tools/blender/measure_mannequin.py -- src/virtual-fitting-room-web/public/models/mannequin-male.glb
```

Conferir na saida: altura entre 150 e 190 cm (se der ~17 ou ~1700, a escala da exportacao esta errada); `_incr` maior e `_decr` menor que o `Basis` na medida correspondente. Versionar os `.glb` e os `.measurements.json`.

### 6.6 Depois dos `.glb`
- O front troca os cilindros pelo modelo (`useGLTF`), escala pela altura, aplica as shape keys pelas medidas do avatar e ganha o botao feminino/masculino. Essa etapa so comeca depois que os arquivos existirem.
- Moldes de roupa (camiseta/calca com as mesmas shape keys) e a foto do produto como textura ficam para a etapa seguinte.

## Pendencias conhecidas
- O codigo foi escrito sem compilar (maquina sem Node e com NuGet bloqueado por TLS); o primeiro build e os primeiros testes podem apontar erros e versoes de pacotes a ajustar.

## Historico
| Data | Alteracao |
|---|---|
| 2026-10-29 | Documento criado: ferramentas, pacotes e comandos do front React, tratamento de imagens C#, API e manequim 3D |
| 2026-10-29 | Secao 0: bloco unico com todos os comandos PowerShell em ordem (instalar, clonar, compilar, testar e rodar) |
| 2026-10-29 | MakeHuman separado trocado pelo MPFB2 (extensao do Blender); secao 6 com o passo a passo dos manequins feminino/masculino, exportacao `.glb` e script `tools/blender/measure_mannequin.py` |
