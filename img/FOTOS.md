# Fotos da loja: como trocar

Todas as fotos ficam em `public/img/ai/`. Para trocar, salve a foto nova **com o mesmo nome** do arquivo
(substituindo o antigo) e rode o build de novo. Nenhuma linha de código precisa mudar.

As fotos atuais são de **demonstração** (geradas). Na loja real entram as fotos da Femme vestindo as peças.

## Tamanhos recomendados

| Uso | Proporção | Tamanho ideal | Onde aparece |
|---|---|---|---|
| Foto principal do produto (`p-*.jpg`) | 2:3 vertical | 1000 × 1500 px | card da vitrine, listagem, PDP |
| Fotos extras do produto (`p-*-2.jpg`, `-3`, ...) | 4:5 ou 2:3 | 1000 × 1250 px | galeria deslizável da PDP |
| Banner do celular (`hero-m1.jpg`) | 4:5 vertical | 1100 × 1375 px (rosto no terço de cima) | topo da home no celular |
| Banner do computador (`hero-1.jpg`) | 16:9 | 1920 × 1080 px (modelo à esquerda) | topo da home no desktop |
| Look da noite (`l-look.jpg`) | 2:3 | 1100 × 1650 px | "Meu escolhido da noite" |
| Loja física (`s-loja.jpg`) | vertical | 1100 × 1375 px ou maior | "Vem provar na loja" |

JPG com qualidade ~85, até ~300 KB cada. Fundo e luz parecidos em todas deixam a vitrine com cara de marca.

## Produto → arquivos

A **primeira** foto é a do card. A galeria da PDP aceita quantas fotos quiser: para incluir mais, acrescente
itens no campo `gallery` do produto em `src/config/catalog.ts` (ou pelo painel `/admin` → Produtos → fotos).

| Produto (slug) | Nome | Arquivos (na ordem da galeria) |
|---|---|---|
| `conjunto-calca-aladim-e-colete` | Conjunto Calça Aladim e Colete | `p-conjunto-aladim.jpg` · `p-conjunto-aladim-2.jpg` |
| `cropped-de-paete-dourado` | Cropped de Paetê Dourado | `p-cropped-paete.jpg` · `l-look.jpg` |
| `saia-longa-off-white` | Saia Longa Off-White | `p-saia-longa.jpg` · `l-look.jpg` |
| `conjunto-peplum-e-short-azul` | Conjunto Peplum e Short Azul | `p-conjunto-peplum.jpg` · `p-conjunto-peplum-2.jpg` |
| `macacao-tomara-que-caia-marinho` | Macacão Tomara que Caia Marinho | `p-macacao-marinho.jpg` · `p-macacao-marinho-2.jpg` |
| `macacao-ombro-unico-vinho` | Macacão Ombro Único Vinho | `p-macacao-vinho.jpg` · `p-macacao-vinho-2.jpg` |
| `macacao-decote-v-off-white` | Macacão Decote V Off-White | `p-macacao-offwhite.jpg` · `p-macacao-offwhite-2.jpg` |
| `conjunto-jeans-colete-e-short` | Conjunto Jeans Colete e Short | `p-conjunto-jeans.jpg` · `p-conjunto-jeans-2.jpg` |
| `regata-com-bojo` | Regata com Bojo | `p-regata-bojo.jpg` · `p-regata-bojo-2.jpg` |
| `conjunto-short-e-blusa-de-linho` | Conjunto Short e Blusa de Linho | `p-conjunto-short.jpg` · `p-conjunto-short-2.jpg` |
| `conjunto-calca-e-cropped` | Conjunto Calça e Cropped | `p-conjunto-cropped.jpg` · `p-conjunto-cropped-2.jpg` |
| `calca-pantalona-preta` | Calça Pantalona Preta | `p-calca-pantalona.jpg` · `p-calca-pantalona-2.jpg` |

Os arquivos `p-*-2.jpg` de hoje são recortes de meio corpo da mesma foto (só para a demonstração da galeria).
O `l-look.jpg` aparece como 2ª foto do Cropped de Paetê e da Saia Longa porque é o look das duas peças juntas.

## Outras fotos

| Arquivo | Onde |
|---|---|
| `hero-1.jpg` | banner da home (desktop) |
| `hero-m1.jpg` | banner da home (celular) |
| `l-look.jpg` | shop the look "Meu escolhido da noite" |
| `s-loja.jpg` | foto da loja física de Jardim Camburi (**trocar pela foto real da loja**) |
| `p-conjunto-cropped.jpg`, `p-macacao-vinho.jpg`, `p-regata-bojo.jpg`, `p-saia-longa.jpg` | capas das categorias (Conjuntos, Macacões, Blusas e croppeds, Saias e calças) |
| `../og.jpg` | imagem de compartilhamento do link (WhatsApp/Instagram), 1200 × 630 px |
