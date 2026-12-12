# Filtros Brave

Lista de filtros para o Brave. O YouTube mostra 5 vídeos por linha. No HLTV, a lista esconde anúncios do csgo-skins.com, do hellcase.com e do g4skins.com, além dos espaços de anúncio escritos em `filtros.txt`.

## Assinar a lista

1. Abra `brave://settings/shields/filters`.
2. Em **Add custom filter lists**, cole este endereço no campo **Enter filter list URL**:

   `https://raw.githubusercontent.com/madmaxpc/FiltrosBrave/main/filtros.txt`

3. Clique em **Add**.

O nome que aparece na lista é **Filtros Brave**. Para buscar uma versão nova do arquivo, use **Update now** nessa linha.

## Colar as regras

1. Abra `brave://settings/shields/filters`.
2. Em **Create custom filters**, cole o conteúdo de `filtros.txt`.
3. Clique em **Save changes**.

## Vídeos por linha

A quantidade no YouTube é o número 5 nesta regra, dentro de `filtros.txt`:

```
youtube.com##ytd-rich-grid-renderer:style(--ytd-rich-grid-items-per-row: 5 !important)
```

Troque só esse 5. Se a lista foi assinada pelo endereço, publique o arquivo de novo e clique em **Update now**. Se as regras foram coladas, grave outra vez com **Save changes**.
