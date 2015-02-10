##Informatsioon

**Lähtekoodi asukoht**: lessons/lesson03

**Varjundajate asukoht**: shaders/lesson03

**Käivituskäsk**:
```
npm run lesson03
```

##Maatriksid
Kätte on jõudnud aeg kasutada maatrikseid. Ei tasu muretseda. Maatriksite jaoks kasutame **glMatrix** teeki, mille abil on võimalik kõik kalkulatsioonid kenasti ära teha. Enne kui edasi minna, tasuks kindlasti vaadata [**koordinaatruumide osa**](Koordinaatruumid).

Kui me tahame objektiga manipuleerida, näiteks seda liiguta on meil vaja maatrikseid, nimelt mudelmaatriksit. Meil oleks vaja 2D ekraanil jätta ka mulje, et me vaatame läbi akna 3D ruumi, milleks kasutame projektsioonimaatriksit.   