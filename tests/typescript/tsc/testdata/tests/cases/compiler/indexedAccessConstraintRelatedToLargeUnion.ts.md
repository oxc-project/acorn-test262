__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Digit",
        "optional": false,
        "typeAnnotation": null,
        "start": 62,
        "end": 67
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSUnionType",
        "types": [
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 70,
              "end": 71
            },
            "start": 70,
            "end": 71
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 74,
              "end": 75
            },
            "start": 74,
            "end": 75
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 2,
              "raw": "2",
              "start": 78,
              "end": 79
            },
            "start": 78,
            "end": 79
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 3,
              "raw": "3",
              "start": 82,
              "end": 83
            },
            "start": 82,
            "end": 83
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 4,
              "raw": "4",
              "start": 86,
              "end": 87
            },
            "start": 86,
            "end": 87
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 5,
              "raw": "5",
              "start": 90,
              "end": 91
            },
            "start": 90,
            "end": 91
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 6,
              "raw": "6",
              "start": 94,
              "end": 95
            },
            "start": 94,
            "end": 95
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 7,
              "raw": "7",
              "start": 98,
              "end": 99
            },
            "start": 98,
            "end": 99
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 8,
              "raw": "8",
              "start": 102,
              "end": 103
            },
            "start": 102,
            "end": 103
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 9,
              "raw": "9",
              "start": 106,
              "end": 107
            },
            "start": 106,
            "end": 107
          }
        ],
        "start": 70,
        "end": 107
      },
      "declare": false,
      "start": 57,
      "end": 108
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Table",
        "optional": false,
        "typeAnnotation": null,
        "start": 114,
        "end": 119
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "t",
              "cooked": "t"
            },
            "tail": false,
            "start": 122,
            "end": 126
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 131,
            "end": 134
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": true,
            "start": 139,
            "end": 141
          }
        ],
        "types": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Digit",
              "optional": false,
              "typeAnnotation": null,
              "start": 126,
              "end": 131
            },
            "typeArguments": null,
            "start": 126,
            "end": 131
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Digit",
              "optional": false,
              "typeAnnotation": null,
              "start": 134,
              "end": 139
            },
            "typeArguments": null,
            "start": 134,
            "end": 139
          }
        ],
        "start": 122,
        "end": 141
      },
      "declare": false,
      "start": 109,
      "end": 142
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "TableColumn",
        "optional": false,
        "typeAnnotation": null,
        "start": 162,
        "end": 173
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 174,
              "end": 175
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Table",
                "optional": false,
                "typeAnnotation": null,
                "start": 184,
                "end": 189
              },
              "typeArguments": null,
              "start": 184,
              "end": 189
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 174,
            "end": 189
          }
        ],
        "start": 173,
        "end": 190
      },
      "typeAnnotation": {
        "type": "TSUnionType",
        "types": [
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "id",
              "raw": "\"id\"",
              "start": 193,
              "end": 197
            },
            "start": 193,
            "end": 197
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "name",
              "raw": "\"name\"",
              "start": 200,
              "end": 206
            },
            "start": 200,
            "end": 206
          },
          {
            "type": "TSTemplateLiteralType",
            "quasis": [
              {
                "type": "TemplateElement",
                "value": {
                  "raw": "",
                  "cooked": ""
                },
                "tail": false,
                "start": 209,
                "end": 212
              },
              {
                "type": "TemplateElement",
                "value": {
                  "raw": "_c",
                  "cooked": "_c"
                },
                "tail": false,
                "start": 213,
                "end": 218
              },
              {
                "type": "TemplateElement",
                "value": {
                  "raw": "",
                  "cooked": ""
                },
                "tail": true,
                "start": 223,
                "end": 225
              }
            ],
            "types": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 212,
                  "end": 213
                },
                "typeArguments": null,
                "start": 212,
                "end": 213
              },
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Digit",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 218,
                  "end": 223
                },
                "typeArguments": null,
                "start": 218,
                "end": 223
              }
            ],
            "start": 209,
            "end": 225
          }
        ],
        "start": 193,
        "end": 225
      },
      "declare": false,
      "start": 157,
      "end": 226
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ColumnMap",
        "optional": false,
        "typeAnnotation": null,
        "start": 257,
        "end": 266
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSMappedType",
        "key": {
          "type": "Identifier",
          "decorators": [],
          "name": "T",
          "optional": false,
          "typeAnnotation": null,
          "start": 272,
          "end": 273
        },
        "constraint": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "Table",
            "optional": false,
            "typeAnnotation": null,
            "start": 277,
            "end": 282
          },
          "typeArguments": null,
          "start": 277,
          "end": 282
        },
        "nameType": null,
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "TableColumn",
            "optional": false,
            "typeAnnotation": null,
            "start": 285,
            "end": 296
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 297,
                  "end": 298
                },
                "typeArguments": null,
                "start": 297,
                "end": 298
              }
            ],
            "start": 296,
            "end": 299
          },
          "start": 285,
          "end": 299
        },
        "optional": false,
        "readonly": null,
        "start": 269,
        "end": 301
      },
      "declare": false,
      "start": 252,
      "end": 302
    },
    {
      "type": "TSInterfaceDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Columns",
        "optional": false,
        "typeAnnotation": null,
        "start": 313,
        "end": 320
      },
      "typeParameters": null,
      "extends": [
        {
          "type": "TSInterfaceHeritage",
          "expression": {
            "type": "Identifier",
            "decorators": [],
            "name": "ColumnMap",
            "optional": false,
            "typeAnnotation": null,
            "start": 329,
            "end": 338
          },
          "typeArguments": null,
          "start": 329,
          "end": 338
        }
      ],
      "body": {
        "type": "TSInterfaceBody",
        "body": [],
        "start": 339,
        "end": 341
      },
      "declare": false,
      "start": 303,
      "end": 341
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Column",
        "optional": false,
        "typeAnnotation": null,
        "start": 347,
        "end": 353
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "TableColumn",
          "optional": false,
          "typeAnnotation": null,
          "start": 356,
          "end": 367
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Table",
                "optional": false,
                "typeAnnotation": null,
                "start": 368,
                "end": 373
              },
              "typeArguments": null,
              "start": 368,
              "end": 373
            }
          ],
          "start": 367,
          "end": 374
        },
        "start": 356,
        "end": 374
      },
      "declare": false,
      "start": 342,
      "end": 375
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ColumnFor",
        "optional": false,
        "typeAnnotation": null,
        "start": 381,
        "end": 390
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 391,
              "end": 392
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Table",
                "optional": false,
                "typeAnnotation": null,
                "start": 401,
                "end": 406
              },
              "typeArguments": null,
              "start": 401,
              "end": 406
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 391,
            "end": 406
          }
        ],
        "start": 390,
        "end": 407
      },
      "typeAnnotation": {
        "type": "TSIndexedAccessType",
        "objectType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "Columns",
            "optional": false,
            "typeAnnotation": null,
            "start": 410,
            "end": 417
          },
          "typeArguments": null,
          "start": 410,
          "end": 417
        },
        "indexType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 418,
            "end": 419
          },
          "typeArguments": null,
          "start": 418,
          "end": 419
        },
        "start": 410,
        "end": 420
      },
      "declare": false,
      "start": 376,
      "end": 421
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "parent",
        "optional": false,
        "typeAnnotation": null,
        "start": 440,
        "end": 446
      },
      "generator": false,
      "async": false,
      "declare": true,
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "C",
              "optional": false,
              "typeAnnotation": null,
              "start": 447,
              "end": 448
            },
            "constraint": {
              "type": "TSUnionType",
              "types": [
                {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Column",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 457,
                    "end": 463
                  },
                  "typeArguments": null,
                  "start": 457,
                  "end": 463
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 466,
                  "end": 475
                }
              ],
              "start": 457,
              "end": 475
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 447,
            "end": 475
          }
        ],
        "start": 446,
        "end": 476
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "column",
          "optional": true,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "C",
                "optional": false,
                "typeAnnotation": null,
                "start": 486,
                "end": 487
              },
              "typeArguments": null,
              "start": 486,
              "end": 487
            },
            "start": 484,
            "end": 487
          },
          "start": 477,
          "end": 487
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "C",
            "optional": false,
            "typeAnnotation": null,
            "start": 490,
            "end": 491
          },
          "typeArguments": null,
          "start": 490,
          "end": 491
        },
        "start": 488,
        "end": 491
      },
      "body": null,
      "expression": false,
      "start": 423,
      "end": 492
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": {
        "type": "FunctionDeclaration",
        "id": {
          "type": "Identifier",
          "decorators": [],
          "name": "parentOf",
          "optional": false,
          "typeAnnotation": null,
          "start": 510,
          "end": 518
        },
        "generator": false,
        "async": false,
        "declare": false,
        "typeParameters": {
          "type": "TSTypeParameterDeclaration",
          "params": [
            {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 519,
                "end": 520
              },
              "constraint": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Table",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 529,
                  "end": 534
                },
                "typeArguments": null,
                "start": 529,
                "end": 534
              },
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 519,
              "end": 534
            }
          ],
          "start": 518,
          "end": 535
        },
        "params": [
          {
            "type": "Identifier",
            "decorators": [],
            "name": "column",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ColumnFor",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 544,
                  "end": 553
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "T",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 554,
                        "end": 555
                      },
                      "typeArguments": null,
                      "start": 554,
                      "end": 555
                    }
                  ],
                  "start": 553,
                  "end": 556
                },
                "start": 544,
                "end": 556
              },
              "start": 542,
              "end": 556
            },
            "start": 536,
            "end": 556
          }
        ],
        "returnType": null,
        "body": {
          "type": "BlockStatement",
          "body": [
            {
              "type": "ReturnStatement",
              "argument": {
                "type": "CallExpression",
                "callee": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "parent",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 571,
                  "end": 577
                },
                "typeArguments": null,
                "arguments": [
                  {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "column",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 578,
                    "end": 584
                  }
                ],
                "optional": false,
                "start": 571,
                "end": 585
              },
              "start": 564,
              "end": 586
            }
          ],
          "start": 558,
          "end": 588
        },
        "expression": false,
        "start": 501,
        "end": 588
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 494,
      "end": 588
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 588
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "type",
    "start": 57,
    "end": 61
  },
  {
    "type": "Identifier",
    "value": "Digit",
    "start": 62,
    "end": 67
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 68,
    "end": 69
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 70,
    "end": 71
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 72,
    "end": 73
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 74,
    "end": 75
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 76,
    "end": 77
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 78,
    "end": 79
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 80,
    "end": 81
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 82,
    "end": 83
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 84,
    "end": 85
  },
  {
    "type": "Numeric",
    "value": "4",
    "start": 86,
    "end": 87
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 88,
    "end": 89
  },
  {
    "type": "Numeric",
    "value": "5",
    "start": 90,
    "end": 91
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 92,
    "end": 93
  },
  {
    "type": "Numeric",
    "value": "6",
    "start": 94,
    "end": 95
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 96,
    "end": 97
  },
  {
    "type": "Numeric",
    "value": "7",
    "start": 98,
    "end": 99
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 100,
    "end": 101
  },
  {
    "type": "Numeric",
    "value": "8",
    "start": 102,
    "end": 103
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 104,
    "end": 105
  },
  {
    "type": "Numeric",
    "value": "9",
    "start": 106,
    "end": 107
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 107,
    "end": 108
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 109,
    "end": 113
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 114,
    "end": 119
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 120,
    "end": 121
  },
  {
    "type": "Template",
    "value": "`t${",
    "start": 122,
    "end": 126
  },
  {
    "type": "Identifier",
    "value": "Digit",
    "start": 126,
    "end": 131
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 131,
    "end": 134
  },
  {
    "type": "Identifier",
    "value": "Digit",
    "start": 134,
    "end": 139
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 139,
    "end": 141
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 141,
    "end": 142
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 157,
    "end": 161
  },
  {
    "type": "Identifier",
    "value": "TableColumn",
    "start": 162,
    "end": 173
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 173,
    "end": 174
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 174,
    "end": 175
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 176,
    "end": 183
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 184,
    "end": 189
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 189,
    "end": 190
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 191,
    "end": 192
  },
  {
    "type": "String",
    "value": "\"id\"",
    "start": 193,
    "end": 197
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 198,
    "end": 199
  },
  {
    "type": "String",
    "value": "\"name\"",
    "start": 200,
    "end": 206
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 207,
    "end": 208
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 209,
    "end": 212
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 212,
    "end": 213
  },
  {
    "type": "Template",
    "value": "}_c${",
    "start": 213,
    "end": 218
  },
  {
    "type": "Identifier",
    "value": "Digit",
    "start": 218,
    "end": 223
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 223,
    "end": 225
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 225,
    "end": 226
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 252,
    "end": 256
  },
  {
    "type": "Identifier",
    "value": "ColumnMap",
    "start": 257,
    "end": 266
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 267,
    "end": 268
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 269,
    "end": 270
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 271,
    "end": 272
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 272,
    "end": 273
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 274,
    "end": 276
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 277,
    "end": 282
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 282,
    "end": 283
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 283,
    "end": 284
  },
  {
    "type": "Identifier",
    "value": "TableColumn",
    "start": 285,
    "end": 296
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 296,
    "end": 297
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 297,
    "end": 298
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 298,
    "end": 299
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 300,
    "end": 301
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 301,
    "end": 302
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 303,
    "end": 312
  },
  {
    "type": "Identifier",
    "value": "Columns",
    "start": 313,
    "end": 320
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 321,
    "end": 328
  },
  {
    "type": "Identifier",
    "value": "ColumnMap",
    "start": 329,
    "end": 338
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 339,
    "end": 340
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 340,
    "end": 341
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 342,
    "end": 346
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 347,
    "end": 353
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 354,
    "end": 355
  },
  {
    "type": "Identifier",
    "value": "TableColumn",
    "start": 356,
    "end": 367
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 367,
    "end": 368
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 368,
    "end": 373
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 373,
    "end": 374
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 374,
    "end": 375
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 376,
    "end": 380
  },
  {
    "type": "Identifier",
    "value": "ColumnFor",
    "start": 381,
    "end": 390
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 390,
    "end": 391
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 391,
    "end": 392
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 393,
    "end": 400
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 401,
    "end": 406
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 406,
    "end": 407
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 408,
    "end": 409
  },
  {
    "type": "Identifier",
    "value": "Columns",
    "start": 410,
    "end": 417
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 417,
    "end": 418
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 418,
    "end": 419
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 419,
    "end": 420
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 420,
    "end": 421
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 423,
    "end": 430
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 431,
    "end": 439
  },
  {
    "type": "Identifier",
    "value": "parent",
    "start": 440,
    "end": 446
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 446,
    "end": 447
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 447,
    "end": 448
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 449,
    "end": 456
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 457,
    "end": 463
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 464,
    "end": 465
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 466,
    "end": 475
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 475,
    "end": 476
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 476,
    "end": 477
  },
  {
    "type": "Identifier",
    "value": "column",
    "start": 477,
    "end": 483
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 483,
    "end": 484
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 484,
    "end": 485
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 486,
    "end": 487
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 487,
    "end": 488
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 488,
    "end": 489
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 490,
    "end": 491
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 491,
    "end": 492
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 494,
    "end": 500
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 501,
    "end": 509
  },
  {
    "type": "Identifier",
    "value": "parentOf",
    "start": 510,
    "end": 518
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 518,
    "end": 519
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 519,
    "end": 520
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 521,
    "end": 528
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 529,
    "end": 534
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 534,
    "end": 535
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 535,
    "end": 536
  },
  {
    "type": "Identifier",
    "value": "column",
    "start": 536,
    "end": 542
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 542,
    "end": 543
  },
  {
    "type": "Identifier",
    "value": "ColumnFor",
    "start": 544,
    "end": 553
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 553,
    "end": 554
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 554,
    "end": 555
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 555,
    "end": 556
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 556,
    "end": 557
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 558,
    "end": 559
  },
  {
    "type": "Keyword",
    "value": "return",
    "start": 564,
    "end": 570
  },
  {
    "type": "Identifier",
    "value": "parent",
    "start": 571,
    "end": 577
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 577,
    "end": 578
  },
  {
    "type": "Identifier",
    "value": "column",
    "start": 578,
    "end": 584
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 584,
    "end": 585
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 585,
    "end": 586
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 587,
    "end": 588
  }
]
```
