# Filtros Brave

Lista de filtros para o Brave. No YouTube, a grade mostra 5 vídeos por linha. No HLTV, a lista esconde anúncios do csgo-skins.com, do hellcase.com e do g4skins.com, além dos espaços de anúncio descritos em `filtros.txt`.

Use só um dos caminhos abaixo. Assinar e colar ao mesmo tempo aplica as mesmas regras duas vezes.

Os nomes de botão abaixo são os do Brave em inglês. O endereço `brave://settings/shields/filters` abre a página **Content Filters**.

## Assinar a lista

1. Abra `brave://settings/shields/filters`.
2. Em **Add custom filter lists**, cole este endereço no campo **Enter filter list URL**:

   `https://raw.githubusercontent.com/madmaxpc/FiltrosBrave/main/filtros.txt`

3. Clique em **Add**.

Nessa seção o Brave avisa que passa a consultar o endereço de tempos em tempos, e que isso revela o seu IP ao servidor da lista.

Quando a assinatura funciona, aparece **Custom lists** com uma linha marcada. Em **List title** o nome é **Filtros Brave**. Em **Last updated** aparece há quanto tempo o arquivo foi baixado.

O menu **⋮** dessa linha tem três ações:

- **Update now** baixa o arquivo de novo.
- **View source** mostra o texto que o Brave guardou.
- **Unsubscribe** remove a lista.

## Colar as regras

1. Abra `brave://settings/shields/filters`.
2. Em **Create custom filters**, cole o conteúdo de `filtros.txt`.
3. Clique em **Save changes**.

## Vídeos por linha

A quantidade no YouTube é o número 5 nesta regra, dentro de `filtros.txt`:

```
youtube.com##ytd-rich-grid-renderer:style(--ytd-rich-grid-items-per-row: 5 !important)
```

Troque só esse 5. Se a lista foi assinada, publique o arquivo de novo e use **Update now**. Se as regras foram coladas, grave outra vez com **Save changes**.
