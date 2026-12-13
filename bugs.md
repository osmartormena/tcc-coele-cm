# Known bugs

A NBR 14724:2011 exige que *títulos que ocupem mais de uma linha devem ser, a partir da segunda linha, alinhados abaixo da primeira letra da primeira palavra do título*. Não há uma forma de implementar isso usando a classe memoir para os títulos dos capítulos, embora esse problema não seja aparente com os títulos padrão do modelo.

Há um problema com citações no modelo autor-data, onde autor e ano se repetem em diferentes obras. O ano é sufixado por a, b, c, etc, para tornar o indicador único. Porém, isso não aparece na lista de referências. Este _bug_ está sendo corrigido.
