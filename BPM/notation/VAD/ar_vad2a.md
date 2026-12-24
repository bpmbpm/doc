## 1

Mermaid-схема:
- удалён блок «Семантическая оговорка» и пунктирные связи к нему;
- из подписей predicates убраны номера и API-имена;
- все predicates, **кроме** `is input for / has as input`, выделены толстыми стрелками `==>`;
- `is input for / has as input` оставлен обычной стрелкой `-->`;
- добавлены `Organizational unit` и `Cluster/Data model` со связями `provides` и `is used by`;
- объекты показаны без номеров типов и API-имён.

```mermaid
flowchart LR
    subgraph INPUTS["Входы функции (Source → Function)"]
        C_in["Class"]
        CL_in["Cluster/Data model"]
        PK_in["Package"]
        TT_in["Technical term"]
        PS_in["Product/Service"]
    end

    F["Function"]

    subgraph OUTPUTS["Выходы функции (Function → Target)"]
        C_out["Class"]
        CL_out["Cluster/Data model"]
        PK_out["Package"]
        TT_out["Technical term"]
        PS_out["Product/Service"]
    end

    subgraph ORG["Organizational unit ↔ Cluster/Data model"]
        OU["Organizational unit"]
        CL_ORG["Cluster/Data model"]
    end

    C_in -->|is input for / has as input| F
    CL_in -->|is input for / has as input| F
    PK_in -->|is input for / has as input| F
    TT_in -->|is input for / has as input| F
    PS_in -->|is input for / has as input| F

    PS_in ==>|is used by / uses| F
    PS_in ==>|is consumed by / consumes| F

    F ==>|has as output / is output of| C_out
    F ==>|has as output / is output of| CL_out
    F ==>|has as output / is output of| PK_out
    F ==>|has as output / is output of| TT_out
    F ==>|has as output / is output of| PS_out
    F ==>|produces / is produced by| PS_out

    OU ==>|provides / is provided by| CL_ORG
    CL_ORG ==>|is used by / uses| OU
```

**Пояснение:**  
Толстые стрелки `==>` показывают predicates, которые нужно выделить: `is used by`, `is consumed by`, `has as output`, `produces`, `provides`, `is used by`. Обычные стрелки `-->` оставлены только для `is input for / has as input`. Все номера и API-имена predicates из подписей удалены.

## 1.1
Схема исправлена по замечаниям:

- `has as output / is output of` теперь **обычные стрелки** `-->`, не выделяются;
- `is used by / uses` и `provides / is provided by` **не вынесены в отдельный subgraph** — показаны отдельными рёбрами между `Organizational unit` и `Cluster/Data model`;
- выделены толстыми стрелками `==>` только: `is used by / uses`, `is consumed by / consumes`, `produces / is produced by`, `provides / is provided by`;
- номера и API-имена предикатов убраны;
- блок «Семантическая оговорка» удалён.

Схема построена по таблице 3.2.128 из [ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf).

```mermaid
flowchart LR
    subgraph INPUTS["Входы функции (Source → Function)"]
        C_in["Class"]
        CL_in["Cluster/Data model"]
        PK_in["Package"]
        TT_in["Technical term"]
        PS_in["Product/Service"]
    end

    F["Function"]

    subgraph OUTPUTS["Выходы функции (Function → Target)"]
        C_out["Class"]
        CL_out["Cluster/Data model"]
        PK_out["Package"]
        TT_out["Technical term"]
        PS_out["Product/Service"]
    end

    OU["Organizational unit"]
    CL_ORG["Cluster/Data model"]

    C_in -->|is input for / has as input| F
    CL_in -->|is input for / has as input| F
    PK_in -->|is input for / has as input| F
    TT_in -->|is input for / has as input| F
    PS_in -->|is input for / has as input| F

    PS_in ==>|is used by / uses| F
    PS_in ==>|is consumed by / consumes| F

    F -->|has as output / is output of| C_out
    F -->|has as output / is output of| CL_out
    F -->|has as output / is output of| PK_out
    F -->|has as output / is output of| TT_out
    F -->|has as output / is output of| PS_out

    F ==>|produces / is produced by| PS_out

    OU ==>|provides / is provided by| CL_ORG
    CL_ORG ==>|is used by / uses| OU
```

### Итоговый блок ссылок

```markdown
[ARIS_10-0sr3_Method_Reference.pdf (GitHub)](https://github.com/bpmbpm/doc/blob/main/BPM/ARIS/SCHEER/BASE/ARIS_10-0sr3_Method_Reference.pdf)
[ARIS 10 Method Reference (online)](https://docs.aris.com/10.0.27.0/yay-method-reference/en/#/home/419262/en/1)
[ARIS 10 Method Manual (PDF)](https://docs.aris.com/latest/yaa-method-guide/en/Method-Manual.pdf)
```
