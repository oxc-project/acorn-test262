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
        "name": "Unpacked",
        "optional": false,
        "typeAnnotation": null,
        "start": 5,
        "end": 13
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
              "start": 14,
              "end": 15
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 14,
            "end": 15
          }
        ],
        "start": 13,
        "end": 16
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 23,
            "end": 24
          },
          "typeArguments": null,
          "start": 23,
          "end": 24
        },
        "extendsType": {
          "type": "TSArrayType",
          "elementType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 40,
                "end": 41
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 40,
              "end": 41
            },
            "start": 34,
            "end": 41
          },
          "start": 33,
          "end": 44
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "U",
            "optional": false,
            "typeAnnotation": null,
            "start": 47,
            "end": 48
          },
          "typeArguments": null,
          "start": 47,
          "end": 48
        },
        "falseType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 55,
              "end": 56
            },
            "typeArguments": null,
            "start": 55,
            "end": 56
          },
          "extendsType": {
            "type": "TSFunctionType",
            "typeParameters": null,
            "params": [
              {
                "type": "RestElement",
                "decorators": [],
                "argument": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "args",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 69,
                  "end": 73
                },
                "optional": false,
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSArrayType",
                    "elementType": {
                      "type": "TSAnyKeyword",
                      "start": 75,
                      "end": 78
                    },
                    "start": 75,
                    "end": 80
                  },
                  "start": 73,
                  "end": 80
                },
                "value": null,
                "start": 66,
                "end": 80
              }
            ],
            "returnType": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 91,
                    "end": 92
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 91,
                  "end": 92
                },
                "start": 85,
                "end": 92
              },
              "start": 82,
              "end": 92
            },
            "start": 65,
            "end": 92
          },
          "trueType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 95,
              "end": 96
            },
            "typeArguments": null,
            "start": 95,
            "end": 96
          },
          "falseType": {
            "type": "TSConditionalType",
            "checkType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 103,
                "end": 104
              },
              "typeArguments": null,
              "start": 103,
              "end": 104
            },
            "extendsType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Promise",
                "optional": false,
                "typeAnnotation": null,
                "start": 113,
                "end": 120
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSInferType",
                    "typeParameter": {
                      "type": "TSTypeParameter",
                      "name": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "U",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 127,
                        "end": 128
                      },
                      "constraint": null,
                      "default": null,
                      "in": false,
                      "out": false,
                      "const": false,
                      "start": 127,
                      "end": 128
                    },
                    "start": 121,
                    "end": 128
                  }
                ],
                "start": 120,
                "end": 129
              },
              "start": 113,
              "end": 129
            },
            "trueType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 132,
                "end": 133
              },
              "typeArguments": null,
              "start": 132,
              "end": 133
            },
            "falseType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 140,
                "end": 141
              },
              "typeArguments": null,
              "start": 140,
              "end": 141
            },
            "start": 103,
            "end": 141
          },
          "start": 55,
          "end": 141
        },
        "start": 23,
        "end": 141
      },
      "declare": false,
      "start": 0,
      "end": 142
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T00",
        "optional": false,
        "typeAnnotation": null,
        "start": 149,
        "end": 152
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Unpacked",
          "optional": false,
          "typeAnnotation": null,
          "start": 155,
          "end": 163
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSStringKeyword",
              "start": 164,
              "end": 170
            }
          ],
          "start": 163,
          "end": 171
        },
        "start": 155,
        "end": 171
      },
      "declare": false,
      "start": 144,
      "end": 172
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T01",
        "optional": false,
        "typeAnnotation": null,
        "start": 189,
        "end": 192
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Unpacked",
          "optional": false,
          "typeAnnotation": null,
          "start": 195,
          "end": 203
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSStringKeyword",
                "start": 204,
                "end": 210
              },
              "start": 204,
              "end": 212
            }
          ],
          "start": 203,
          "end": 213
        },
        "start": 195,
        "end": 213
      },
      "declare": false,
      "start": 184,
      "end": 214
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T02",
        "optional": false,
        "typeAnnotation": null,
        "start": 231,
        "end": 234
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Unpacked",
          "optional": false,
          "typeAnnotation": null,
          "start": 237,
          "end": 245
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSStringKeyword",
                  "start": 252,
                  "end": 258
                },
                "start": 249,
                "end": 258
              },
              "start": 246,
              "end": 258
            }
          ],
          "start": 245,
          "end": 259
        },
        "start": 237,
        "end": 259
      },
      "declare": false,
      "start": 226,
      "end": 260
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T03",
        "optional": false,
        "typeAnnotation": null,
        "start": 277,
        "end": 280
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Unpacked",
          "optional": false,
          "typeAnnotation": null,
          "start": 283,
          "end": 291
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Promise",
                "optional": false,
                "typeAnnotation": null,
                "start": 292,
                "end": 299
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSStringKeyword",
                    "start": 300,
                    "end": 306
                  }
                ],
                "start": 299,
                "end": 307
              },
              "start": 292,
              "end": 307
            }
          ],
          "start": 291,
          "end": 308
        },
        "start": 283,
        "end": 308
      },
      "declare": false,
      "start": 272,
      "end": 309
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T04",
        "optional": false,
        "typeAnnotation": null,
        "start": 326,
        "end": 329
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Unpacked",
          "optional": false,
          "typeAnnotation": null,
          "start": 332,
          "end": 340
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Unpacked",
                "optional": false,
                "typeAnnotation": null,
                "start": 341,
                "end": 349
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSArrayType",
                    "elementType": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Promise",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 350,
                        "end": 357
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 358,
                            "end": 364
                          }
                        ],
                        "start": 357,
                        "end": 365
                      },
                      "start": 350,
                      "end": 365
                    },
                    "start": 350,
                    "end": 367
                  }
                ],
                "start": 349,
                "end": 368
              },
              "start": 341,
              "end": 368
            }
          ],
          "start": 340,
          "end": 369
        },
        "start": 332,
        "end": 369
      },
      "declare": false,
      "start": 321,
      "end": 370
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T05",
        "optional": false,
        "typeAnnotation": null,
        "start": 387,
        "end": 390
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Unpacked",
          "optional": false,
          "typeAnnotation": null,
          "start": 393,
          "end": 401
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSAnyKeyword",
              "start": 402,
              "end": 405
            }
          ],
          "start": 401,
          "end": 406
        },
        "start": 393,
        "end": 406
      },
      "declare": false,
      "start": 382,
      "end": 407
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T06",
        "optional": false,
        "typeAnnotation": null,
        "start": 421,
        "end": 424
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Unpacked",
          "optional": false,
          "typeAnnotation": null,
          "start": 427,
          "end": 435
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSNeverKeyword",
              "start": 436,
              "end": 441
            }
          ],
          "start": 435,
          "end": 442
        },
        "start": 427,
        "end": 442
      },
      "declare": false,
      "start": 416,
      "end": 443
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f1",
        "optional": false,
        "typeAnnotation": null,
        "start": 464,
        "end": 466
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "s",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSStringKeyword",
              "start": 470,
              "end": 476
            },
            "start": 468,
            "end": 476
          },
          "start": 467,
          "end": 476
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "ReturnStatement",
            "argument": {
              "type": "ObjectExpression",
              "properties": [
                {
                  "type": "Property",
                  "kind": "init",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 493,
                    "end": 494
                  },
                  "value": {
                    "type": "Literal",
                    "value": 1,
                    "raw": "1",
                    "start": 496,
                    "end": 497
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 493,
                  "end": 497
                },
                {
                  "type": "Property",
                  "kind": "init",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 499,
                    "end": 500
                  },
                  "value": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "s",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 502,
                    "end": 503
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 499,
                  "end": 503
                }
              ],
              "start": 491,
              "end": 505
            },
            "start": 484,
            "end": 506
          }
        ],
        "start": 478,
        "end": 508
      },
      "expression": false,
      "start": 455,
      "end": 508
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "C",
        "optional": false,
        "typeAnnotation": null,
        "start": 516,
        "end": 517
      },
      "typeParameters": null,
      "superClass": null,
      "superTypeArguments": null,
      "implements": [],
      "body": {
        "type": "ClassBody",
        "body": [
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "x",
              "optional": false,
              "typeAnnotation": null,
              "start": 524,
              "end": 525
            },
            "typeAnnotation": null,
            "value": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 528,
              "end": 529
            },
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": false,
            "accessibility": null,
            "start": 524,
            "end": 530
          },
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "y",
              "optional": false,
              "typeAnnotation": null,
              "start": 535,
              "end": 536
            },
            "typeAnnotation": null,
            "value": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 539,
              "end": 540
            },
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": false,
            "accessibility": null,
            "start": 535,
            "end": 541
          }
        ],
        "start": 518,
        "end": 543
      },
      "abstract": false,
      "declare": false,
      "start": 510,
      "end": 543
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Abstract",
        "optional": false,
        "typeAnnotation": null,
        "start": 560,
        "end": 568
      },
      "typeParameters": null,
      "superClass": null,
      "superTypeArguments": null,
      "implements": [],
      "body": {
        "type": "ClassBody",
        "body": [
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "x",
              "optional": false,
              "typeAnnotation": null,
              "start": 575,
              "end": 576
            },
            "typeAnnotation": null,
            "value": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 579,
              "end": 580
            },
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": false,
            "accessibility": null,
            "start": 575,
            "end": 581
          },
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "y",
              "optional": false,
              "typeAnnotation": null,
              "start": 586,
              "end": 587
            },
            "typeAnnotation": null,
            "value": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 590,
              "end": 591
            },
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": false,
            "accessibility": null,
            "start": 586,
            "end": 592
          }
        ],
        "start": 569,
        "end": 594
      },
      "abstract": true,
      "declare": false,
      "start": 545,
      "end": 594
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T10",
        "optional": false,
        "typeAnnotation": null,
        "start": 601,
        "end": 604
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 607,
          "end": 617
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSStringKeyword",
                  "start": 624,
                  "end": 630
                },
                "start": 621,
                "end": 630
              },
              "start": 618,
              "end": 630
            }
          ],
          "start": 617,
          "end": 631
        },
        "start": 607,
        "end": 631
      },
      "declare": false,
      "start": 596,
      "end": 632
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T11",
        "optional": false,
        "typeAnnotation": null,
        "start": 649,
        "end": 652
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 655,
          "end": 665
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "s",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 670,
                      "end": 676
                    },
                    "start": 668,
                    "end": 676
                  },
                  "start": 667,
                  "end": 676
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSVoidKeyword",
                  "start": 681,
                  "end": 685
                },
                "start": 678,
                "end": 685
              },
              "start": 666,
              "end": 685
            }
          ],
          "start": 665,
          "end": 686
        },
        "start": 655,
        "end": 686
      },
      "declare": false,
      "start": 644,
      "end": 687
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T12",
        "optional": false,
        "typeAnnotation": null,
        "start": 702,
        "end": 705
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 708,
          "end": 718
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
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
                      "start": 721,
                      "end": 722
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 721,
                    "end": 722
                  }
                ],
                "start": 720,
                "end": 723
              },
              "params": [],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "T",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 729,
                    "end": 730
                  },
                  "typeArguments": null,
                  "start": 729,
                  "end": 730
                },
                "start": 726,
                "end": 730
              },
              "start": 720,
              "end": 730
            }
          ],
          "start": 718,
          "end": 732
        },
        "start": 708,
        "end": 732
      },
      "declare": false,
      "start": 697,
      "end": 733
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T13",
        "optional": false,
        "typeAnnotation": null,
        "start": 746,
        "end": 749
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 752,
          "end": 762
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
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
                      "start": 765,
                      "end": 766
                    },
                    "constraint": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "U",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 775,
                        "end": 776
                      },
                      "typeArguments": null,
                      "start": 775,
                      "end": 776
                    },
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 765,
                    "end": 776
                  },
                  {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 778,
                      "end": 779
                    },
                    "constraint": {
                      "type": "TSArrayType",
                      "elementType": {
                        "type": "TSNumberKeyword",
                        "start": 788,
                        "end": 794
                      },
                      "start": 788,
                      "end": 796
                    },
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 778,
                    "end": 796
                  }
                ],
                "start": 764,
                "end": 797
              },
              "params": [],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "T",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 803,
                    "end": 804
                  },
                  "typeArguments": null,
                  "start": 803,
                  "end": 804
                },
                "start": 800,
                "end": 804
              },
              "start": 764,
              "end": 804
            }
          ],
          "start": 762,
          "end": 806
        },
        "start": 752,
        "end": 806
      },
      "declare": false,
      "start": 741,
      "end": 807
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T14",
        "optional": false,
        "typeAnnotation": null,
        "start": 826,
        "end": 829
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 832,
          "end": 842
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeQuery",
              "exprName": {
                "type": "Identifier",
                "decorators": [],
                "name": "f1",
                "optional": false,
                "typeAnnotation": null,
                "start": 850,
                "end": 852
              },
              "typeArguments": null,
              "start": 843,
              "end": 852
            }
          ],
          "start": 842,
          "end": 853
        },
        "start": 832,
        "end": 853
      },
      "declare": false,
      "start": 821,
      "end": 854
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T15",
        "optional": false,
        "typeAnnotation": null,
        "start": 889,
        "end": 892
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 895,
          "end": 905
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSAnyKeyword",
              "start": 906,
              "end": 909
            }
          ],
          "start": 905,
          "end": 910
        },
        "start": 895,
        "end": 910
      },
      "declare": false,
      "start": 884,
      "end": 911
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T16",
        "optional": false,
        "typeAnnotation": null,
        "start": 925,
        "end": 928
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 931,
          "end": 941
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSNeverKeyword",
              "start": 942,
              "end": 947
            }
          ],
          "start": 941,
          "end": 948
        },
        "start": 931,
        "end": 948
      },
      "declare": false,
      "start": 920,
      "end": 949
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T17",
        "optional": false,
        "typeAnnotation": null,
        "start": 965,
        "end": 968
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 971,
          "end": 981
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSStringKeyword",
              "start": 982,
              "end": 988
            }
          ],
          "start": 981,
          "end": 989
        },
        "start": 971,
        "end": 989
      },
      "declare": false,
      "start": 960,
      "end": 990
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T18",
        "optional": false,
        "typeAnnotation": null,
        "start": 1006,
        "end": 1009
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1012,
          "end": 1022
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Function",
                "optional": false,
                "typeAnnotation": null,
                "start": 1023,
                "end": 1031
              },
              "typeArguments": null,
              "start": 1023,
              "end": 1031
            }
          ],
          "start": 1022,
          "end": 1032
        },
        "start": 1012,
        "end": 1032
      },
      "declare": false,
      "start": 1001,
      "end": 1033
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T19",
        "optional": false,
        "typeAnnotation": null,
        "start": 1049,
        "end": 1052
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
              "start": 1053,
              "end": 1054
            },
            "constraint": {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSAnyKeyword",
                "start": 1063,
                "end": 1066
              },
              "start": 1063,
              "end": 1068
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1053,
            "end": 1068
          }
        ],
        "start": 1052,
        "end": 1069
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1072,
          "end": 1082
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1087,
                      "end": 1093
                    },
                    "start": 1085,
                    "end": 1093
                  },
                  "start": 1084,
                  "end": 1093
                },
                {
                  "type": "RestElement",
                  "decorators": [],
                  "argument": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "args",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1098,
                    "end": 1102
                  },
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "T",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1104,
                        "end": 1105
                      },
                      "typeArguments": null,
                      "start": 1104,
                      "end": 1105
                    },
                    "start": 1102,
                    "end": 1105
                  },
                  "value": null,
                  "start": 1095,
                  "end": 1105
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSArrayType",
                  "elementType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "T",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1110,
                      "end": 1111
                    },
                    "typeArguments": null,
                    "start": 1110,
                    "end": 1111
                  },
                  "start": 1110,
                  "end": 1113
                },
                "start": 1107,
                "end": 1113
              },
              "start": 1083,
              "end": 1113
            }
          ],
          "start": 1082,
          "end": 1114
        },
        "start": 1072,
        "end": 1114
      },
      "declare": false,
      "start": 1044,
      "end": 1115
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U10",
        "optional": false,
        "typeAnnotation": null,
        "start": 1130,
        "end": 1133
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InstanceType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1136,
          "end": 1148
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeQuery",
              "exprName": {
                "type": "Identifier",
                "decorators": [],
                "name": "C",
                "optional": false,
                "typeAnnotation": null,
                "start": 1156,
                "end": 1157
              },
              "typeArguments": null,
              "start": 1149,
              "end": 1157
            }
          ],
          "start": 1148,
          "end": 1158
        },
        "start": 1136,
        "end": 1158
      },
      "declare": false,
      "start": 1125,
      "end": 1159
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U11",
        "optional": false,
        "typeAnnotation": null,
        "start": 1171,
        "end": 1174
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InstanceType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1177,
          "end": 1189
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSAnyKeyword",
              "start": 1190,
              "end": 1193
            }
          ],
          "start": 1189,
          "end": 1194
        },
        "start": 1177,
        "end": 1194
      },
      "declare": false,
      "start": 1166,
      "end": 1195
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U12",
        "optional": false,
        "typeAnnotation": null,
        "start": 1209,
        "end": 1212
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InstanceType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1215,
          "end": 1227
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSNeverKeyword",
              "start": 1228,
              "end": 1233
            }
          ],
          "start": 1227,
          "end": 1234
        },
        "start": 1215,
        "end": 1234
      },
      "declare": false,
      "start": 1204,
      "end": 1235
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U13",
        "optional": false,
        "typeAnnotation": null,
        "start": 1251,
        "end": 1254
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InstanceType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1257,
          "end": 1269
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSStringKeyword",
              "start": 1270,
              "end": 1276
            }
          ],
          "start": 1269,
          "end": 1277
        },
        "start": 1257,
        "end": 1277
      },
      "declare": false,
      "start": 1246,
      "end": 1278
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U14",
        "optional": false,
        "typeAnnotation": null,
        "start": 1294,
        "end": 1297
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InstanceType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1300,
          "end": 1312
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Function",
                "optional": false,
                "typeAnnotation": null,
                "start": 1313,
                "end": 1321
              },
              "typeArguments": null,
              "start": 1313,
              "end": 1321
            }
          ],
          "start": 1312,
          "end": 1322
        },
        "start": 1300,
        "end": 1322
      },
      "declare": false,
      "start": 1289,
      "end": 1323
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U15",
        "optional": false,
        "typeAnnotation": null,
        "start": 1339,
        "end": 1342
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InstanceType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1345,
          "end": 1357
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeQuery",
              "exprName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Abstract",
                "optional": false,
                "typeAnnotation": null,
                "start": 1365,
                "end": 1373
              },
              "typeArguments": null,
              "start": 1358,
              "end": 1373
            }
          ],
          "start": 1357,
          "end": 1374
        },
        "start": 1345,
        "end": 1374
      },
      "declare": false,
      "start": 1334,
      "end": 1375
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U16",
        "optional": false,
        "typeAnnotation": null,
        "start": 1394,
        "end": 1397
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
              "start": 1398,
              "end": 1399
            },
            "constraint": {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSAnyKeyword",
                "start": 1408,
                "end": 1411
              },
              "start": 1408,
              "end": 1413
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1398,
            "end": 1413
          }
        ],
        "start": 1397,
        "end": 1414
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InstanceType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1417,
          "end": 1429
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSConstructorType",
              "abstract": false,
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1438,
                      "end": 1444
                    },
                    "start": 1436,
                    "end": 1444
                  },
                  "start": 1435,
                  "end": 1444
                },
                {
                  "type": "RestElement",
                  "decorators": [],
                  "argument": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "args",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1449,
                    "end": 1453
                  },
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "T",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1455,
                        "end": 1456
                      },
                      "typeArguments": null,
                      "start": 1455,
                      "end": 1456
                    },
                    "start": 1453,
                    "end": 1456
                  },
                  "value": null,
                  "start": 1446,
                  "end": 1456
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSArrayType",
                  "elementType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "T",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1461,
                      "end": 1462
                    },
                    "typeArguments": null,
                    "start": 1461,
                    "end": 1462
                  },
                  "start": 1461,
                  "end": 1464
                },
                "start": 1458,
                "end": 1464
              },
              "start": 1430,
              "end": 1464
            }
          ],
          "start": 1429,
          "end": 1465
        },
        "start": 1417,
        "end": 1465
      },
      "declare": false,
      "start": 1389,
      "end": 1466
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U17",
        "optional": false,
        "typeAnnotation": null,
        "start": 1480,
        "end": 1483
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
              "start": 1484,
              "end": 1485
            },
            "constraint": {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSAnyKeyword",
                "start": 1494,
                "end": 1497
              },
              "start": 1494,
              "end": 1499
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1484,
            "end": 1499
          }
        ],
        "start": 1483,
        "end": 1500
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InstanceType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1503,
          "end": 1515
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSConstructorType",
              "abstract": true,
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1533,
                      "end": 1539
                    },
                    "start": 1531,
                    "end": 1539
                  },
                  "start": 1530,
                  "end": 1539
                },
                {
                  "type": "RestElement",
                  "decorators": [],
                  "argument": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "args",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1544,
                    "end": 1548
                  },
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "T",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1550,
                        "end": 1551
                      },
                      "typeArguments": null,
                      "start": 1550,
                      "end": 1551
                    },
                    "start": 1548,
                    "end": 1551
                  },
                  "value": null,
                  "start": 1541,
                  "end": 1551
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSArrayType",
                  "elementType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "T",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1556,
                      "end": 1557
                    },
                    "typeArguments": null,
                    "start": 1556,
                    "end": 1557
                  },
                  "start": 1556,
                  "end": 1559
                },
                "start": 1553,
                "end": 1559
              },
              "start": 1516,
              "end": 1559
            }
          ],
          "start": 1515,
          "end": 1560
        },
        "start": 1503,
        "end": 1560
      },
      "declare": false,
      "start": 1475,
      "end": 1561
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ArgumentType",
        "optional": false,
        "typeAnnotation": null,
        "start": 1576,
        "end": 1588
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
              "start": 1589,
              "end": 1590
            },
            "constraint": {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSAnyKeyword",
                      "start": 1603,
                      "end": 1606
                    },
                    "start": 1601,
                    "end": 1606
                  },
                  "start": 1600,
                  "end": 1606
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSAnyKeyword",
                  "start": 1611,
                  "end": 1614
                },
                "start": 1608,
                "end": 1614
              },
              "start": 1599,
              "end": 1614
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1589,
            "end": 1614
          }
        ],
        "start": 1588,
        "end": 1615
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 1618,
            "end": 1619
          },
          "typeArguments": null,
          "start": 1618,
          "end": 1619
        },
        "extendsType": {
          "type": "TSFunctionType",
          "typeParameters": null,
          "params": [
            {
              "type": "Identifier",
              "decorators": [],
              "name": "a",
              "optional": false,
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSInferType",
                  "typeParameter": {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "A",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1638,
                      "end": 1639
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 1638,
                    "end": 1639
                  },
                  "start": 1632,
                  "end": 1639
                },
                "start": 1630,
                "end": 1639
              },
              "start": 1629,
              "end": 1639
            }
          ],
          "returnType": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSAnyKeyword",
              "start": 1644,
              "end": 1647
            },
            "start": 1641,
            "end": 1647
          },
          "start": 1628,
          "end": 1647
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "A",
            "optional": false,
            "typeAnnotation": null,
            "start": 1650,
            "end": 1651
          },
          "typeArguments": null,
          "start": 1650,
          "end": 1651
        },
        "falseType": {
          "type": "TSAnyKeyword",
          "start": 1654,
          "end": 1657
        },
        "start": 1618,
        "end": 1657
      },
      "declare": false,
      "start": 1571,
      "end": 1658
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T20",
        "optional": false,
        "typeAnnotation": null,
        "start": 1665,
        "end": 1668
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ArgumentType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1671,
          "end": 1683
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSVoidKeyword",
                  "start": 1690,
                  "end": 1694
                },
                "start": 1687,
                "end": 1694
              },
              "start": 1684,
              "end": 1694
            }
          ],
          "start": 1683,
          "end": 1695
        },
        "start": 1671,
        "end": 1695
      },
      "declare": false,
      "start": 1660,
      "end": 1696
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T21",
        "optional": false,
        "typeAnnotation": null,
        "start": 1709,
        "end": 1712
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ArgumentType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1715,
          "end": 1727
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1732,
                      "end": 1738
                    },
                    "start": 1730,
                    "end": 1738
                  },
                  "start": 1729,
                  "end": 1738
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSNumberKeyword",
                  "start": 1743,
                  "end": 1749
                },
                "start": 1740,
                "end": 1749
              },
              "start": 1728,
              "end": 1749
            }
          ],
          "start": 1727,
          "end": 1750
        },
        "start": 1715,
        "end": 1750
      },
      "declare": false,
      "start": 1704,
      "end": 1751
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T22",
        "optional": false,
        "typeAnnotation": null,
        "start": 1768,
        "end": 1771
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ArgumentType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1774,
          "end": 1786
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": true,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1792,
                      "end": 1798
                    },
                    "start": 1790,
                    "end": 1798
                  },
                  "start": 1788,
                  "end": 1798
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSNumberKeyword",
                  "start": 1803,
                  "end": 1809
                },
                "start": 1800,
                "end": 1809
              },
              "start": 1787,
              "end": 1809
            }
          ],
          "start": 1786,
          "end": 1810
        },
        "start": 1774,
        "end": 1810
      },
      "declare": false,
      "start": 1763,
      "end": 1811
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T23",
        "optional": false,
        "typeAnnotation": null,
        "start": 1840,
        "end": 1843
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ArgumentType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1846,
          "end": 1858
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "RestElement",
                  "decorators": [],
                  "argument": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "args",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1863,
                    "end": 1867
                  },
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSArrayType",
                      "elementType": {
                        "type": "TSStringKeyword",
                        "start": 1869,
                        "end": 1875
                      },
                      "start": 1869,
                      "end": 1877
                    },
                    "start": 1867,
                    "end": 1877
                  },
                  "value": null,
                  "start": 1860,
                  "end": 1877
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSNumberKeyword",
                  "start": 1882,
                  "end": 1888
                },
                "start": 1879,
                "end": 1888
              },
              "start": 1859,
              "end": 1888
            }
          ],
          "start": 1858,
          "end": 1889
        },
        "start": 1846,
        "end": 1889
      },
      "declare": false,
      "start": 1835,
      "end": 1890
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T24",
        "optional": false,
        "typeAnnotation": null,
        "start": 1907,
        "end": 1910
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ArgumentType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1913,
          "end": 1925
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1930,
                      "end": 1936
                    },
                    "start": 1928,
                    "end": 1936
                  },
                  "start": 1927,
                  "end": 1936
                },
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "y",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1941,
                      "end": 1947
                    },
                    "start": 1939,
                    "end": 1947
                  },
                  "start": 1938,
                  "end": 1947
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSNumberKeyword",
                  "start": 1952,
                  "end": 1958
                },
                "start": 1949,
                "end": 1958
              },
              "start": 1926,
              "end": 1958
            }
          ],
          "start": 1925,
          "end": 1959
        },
        "start": 1913,
        "end": 1959
      },
      "declare": false,
      "start": 1902,
      "end": 1960
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T25",
        "optional": false,
        "typeAnnotation": null,
        "start": 1976,
        "end": 1979
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ArgumentType",
          "optional": false,
          "typeAnnotation": null,
          "start": 1982,
          "end": 1994
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Function",
                "optional": false,
                "typeAnnotation": null,
                "start": 1995,
                "end": 2003
              },
              "typeArguments": null,
              "start": 1995,
              "end": 2003
            }
          ],
          "start": 1994,
          "end": 2004
        },
        "start": 1982,
        "end": 2004
      },
      "declare": false,
      "start": 1971,
      "end": 2005
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T26",
        "optional": false,
        "typeAnnotation": null,
        "start": 2021,
        "end": 2024
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ArgumentType",
          "optional": false,
          "typeAnnotation": null,
          "start": 2027,
          "end": 2039
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSAnyKeyword",
              "start": 2040,
              "end": 2043
            }
          ],
          "start": 2039,
          "end": 2044
        },
        "start": 2027,
        "end": 2044
      },
      "declare": false,
      "start": 2016,
      "end": 2045
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T27",
        "optional": false,
        "typeAnnotation": null,
        "start": 2059,
        "end": 2062
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ArgumentType",
          "optional": false,
          "typeAnnotation": null,
          "start": 2065,
          "end": 2077
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSNeverKeyword",
              "start": 2078,
              "end": 2083
            }
          ],
          "start": 2077,
          "end": 2084
        },
        "start": 2065,
        "end": 2084
      },
      "declare": false,
      "start": 2054,
      "end": 2085
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "X1",
        "optional": false,
        "typeAnnotation": null,
        "start": 2102,
        "end": 2104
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
              "start": 2105,
              "end": 2106
            },
            "constraint": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2117,
                    "end": 2118
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSAnyKeyword",
                      "start": 2120,
                      "end": 2123
                    },
                    "start": 2118,
                    "end": 2123
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2117,
                  "end": 2124
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "y",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2125,
                    "end": 2126
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSAnyKeyword",
                      "start": 2128,
                      "end": 2131
                    },
                    "start": 2126,
                    "end": 2131
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2125,
                  "end": 2131
                }
              ],
              "start": 2115,
              "end": 2133
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 2105,
            "end": 2133
          }
        ],
        "start": 2104,
        "end": 2134
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 2137,
            "end": 2138
          },
          "typeArguments": null,
          "start": 2137,
          "end": 2138
        },
        "extendsType": {
          "type": "TSTypeLiteral",
          "members": [
            {
              "type": "TSPropertySignature",
              "computed": false,
              "optional": false,
              "readonly": false,
              "key": {
                "type": "Identifier",
                "decorators": [],
                "name": "x",
                "optional": false,
                "typeAnnotation": null,
                "start": 2149,
                "end": 2150
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSInferType",
                  "typeParameter": {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "X",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2158,
                      "end": 2159
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 2158,
                    "end": 2159
                  },
                  "start": 2152,
                  "end": 2159
                },
                "start": 2150,
                "end": 2159
              },
              "accessibility": null,
              "static": false,
              "start": 2149,
              "end": 2160
            },
            {
              "type": "TSPropertySignature",
              "computed": false,
              "optional": false,
              "readonly": false,
              "key": {
                "type": "Identifier",
                "decorators": [],
                "name": "y",
                "optional": false,
                "typeAnnotation": null,
                "start": 2161,
                "end": 2162
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSInferType",
                  "typeParameter": {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "Y",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2170,
                      "end": 2171
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 2170,
                    "end": 2171
                  },
                  "start": 2164,
                  "end": 2171
                },
                "start": 2162,
                "end": 2171
              },
              "accessibility": null,
              "static": false,
              "start": 2161,
              "end": 2171
            }
          ],
          "start": 2147,
          "end": 2173
        },
        "trueType": {
          "type": "TSTupleType",
          "elementTypes": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "X",
                "optional": false,
                "typeAnnotation": null,
                "start": 2177,
                "end": 2178
              },
              "typeArguments": null,
              "start": 2177,
              "end": 2178
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Y",
                "optional": false,
                "typeAnnotation": null,
                "start": 2180,
                "end": 2181
              },
              "typeArguments": null,
              "start": 2180,
              "end": 2181
            }
          ],
          "start": 2176,
          "end": 2182
        },
        "falseType": {
          "type": "TSAnyKeyword",
          "start": 2185,
          "end": 2188
        },
        "start": 2137,
        "end": 2188
      },
      "declare": false,
      "start": 2097,
      "end": 2189
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T30",
        "optional": false,
        "typeAnnotation": null,
        "start": 2196,
        "end": 2199
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X1",
          "optional": false,
          "typeAnnotation": null,
          "start": 2202,
          "end": 2204
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2207,
                    "end": 2208
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSAnyKeyword",
                      "start": 2210,
                      "end": 2213
                    },
                    "start": 2208,
                    "end": 2213
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2207,
                  "end": 2214
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "y",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2215,
                    "end": 2216
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSAnyKeyword",
                      "start": 2218,
                      "end": 2221
                    },
                    "start": 2216,
                    "end": 2221
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2215,
                  "end": 2221
                }
              ],
              "start": 2205,
              "end": 2223
            }
          ],
          "start": 2204,
          "end": 2224
        },
        "start": 2202,
        "end": 2224
      },
      "declare": false,
      "start": 2191,
      "end": 2225
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T31",
        "optional": false,
        "typeAnnotation": null,
        "start": 2246,
        "end": 2249
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X1",
          "optional": false,
          "typeAnnotation": null,
          "start": 2252,
          "end": 2254
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2257,
                    "end": 2258
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNumberKeyword",
                      "start": 2260,
                      "end": 2266
                    },
                    "start": 2258,
                    "end": 2266
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2257,
                  "end": 2267
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "y",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2268,
                    "end": 2269
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 2271,
                      "end": 2277
                    },
                    "start": 2269,
                    "end": 2277
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2268,
                  "end": 2277
                }
              ],
              "start": 2255,
              "end": 2279
            }
          ],
          "start": 2254,
          "end": 2280
        },
        "start": 2252,
        "end": 2280
      },
      "declare": false,
      "start": 2241,
      "end": 2281
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T32",
        "optional": false,
        "typeAnnotation": null,
        "start": 2308,
        "end": 2311
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X1",
          "optional": false,
          "typeAnnotation": null,
          "start": 2314,
          "end": 2316
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2319,
                    "end": 2320
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNumberKeyword",
                      "start": 2322,
                      "end": 2328
                    },
                    "start": 2320,
                    "end": 2328
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2319,
                  "end": 2329
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "y",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2330,
                    "end": 2331
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 2333,
                      "end": 2339
                    },
                    "start": 2331,
                    "end": 2339
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2330,
                  "end": 2340
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "z",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2341,
                    "end": 2342
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 2344,
                      "end": 2351
                    },
                    "start": 2342,
                    "end": 2351
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2341,
                  "end": 2351
                }
              ],
              "start": 2317,
              "end": 2353
            }
          ],
          "start": 2316,
          "end": 2354
        },
        "start": 2314,
        "end": 2354
      },
      "declare": false,
      "start": 2303,
      "end": 2355
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "X2",
        "optional": false,
        "typeAnnotation": null,
        "start": 2383,
        "end": 2385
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
              "start": 2386,
              "end": 2387
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 2386,
            "end": 2387
          }
        ],
        "start": 2385,
        "end": 2388
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 2391,
            "end": 2392
          },
          "typeArguments": null,
          "start": 2391,
          "end": 2392
        },
        "extendsType": {
          "type": "TSTypeLiteral",
          "members": [
            {
              "type": "TSPropertySignature",
              "computed": false,
              "optional": false,
              "readonly": false,
              "key": {
                "type": "Identifier",
                "decorators": [],
                "name": "a",
                "optional": false,
                "typeAnnotation": null,
                "start": 2403,
                "end": 2404
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSInferType",
                  "typeParameter": {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2412,
                      "end": 2413
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 2412,
                    "end": 2413
                  },
                  "start": 2406,
                  "end": 2413
                },
                "start": 2404,
                "end": 2413
              },
              "accessibility": null,
              "static": false,
              "start": 2403,
              "end": 2414
            },
            {
              "type": "TSPropertySignature",
              "computed": false,
              "optional": false,
              "readonly": false,
              "key": {
                "type": "Identifier",
                "decorators": [],
                "name": "b",
                "optional": false,
                "typeAnnotation": null,
                "start": 2415,
                "end": 2416
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSInferType",
                  "typeParameter": {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2424,
                      "end": 2425
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 2424,
                    "end": 2425
                  },
                  "start": 2418,
                  "end": 2425
                },
                "start": 2416,
                "end": 2425
              },
              "accessibility": null,
              "static": false,
              "start": 2415,
              "end": 2425
            }
          ],
          "start": 2401,
          "end": 2427
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "U",
            "optional": false,
            "typeAnnotation": null,
            "start": 2430,
            "end": 2431
          },
          "typeArguments": null,
          "start": 2430,
          "end": 2431
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 2434,
          "end": 2439
        },
        "start": 2391,
        "end": 2439
      },
      "declare": false,
      "start": 2378,
      "end": 2440
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T40",
        "optional": false,
        "typeAnnotation": null,
        "start": 2447,
        "end": 2450
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X2",
          "optional": false,
          "typeAnnotation": null,
          "start": 2453,
          "end": 2455
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [],
              "start": 2456,
              "end": 2458
            }
          ],
          "start": 2455,
          "end": 2459
        },
        "start": 2453,
        "end": 2459
      },
      "declare": false,
      "start": 2442,
      "end": 2460
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T41",
        "optional": false,
        "typeAnnotation": null,
        "start": 2476,
        "end": 2479
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X2",
          "optional": false,
          "typeAnnotation": null,
          "start": 2482,
          "end": 2484
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2487,
                    "end": 2488
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 2490,
                      "end": 2496
                    },
                    "start": 2488,
                    "end": 2496
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2487,
                  "end": 2496
                }
              ],
              "start": 2485,
              "end": 2498
            }
          ],
          "start": 2484,
          "end": 2499
        },
        "start": 2482,
        "end": 2499
      },
      "declare": false,
      "start": 2471,
      "end": 2500
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T42",
        "optional": false,
        "typeAnnotation": null,
        "start": 2516,
        "end": 2519
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X2",
          "optional": false,
          "typeAnnotation": null,
          "start": 2522,
          "end": 2524
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2527,
                    "end": 2528
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 2530,
                      "end": 2536
                    },
                    "start": 2528,
                    "end": 2536
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2527,
                  "end": 2537
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2538,
                    "end": 2539
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 2541,
                      "end": 2547
                    },
                    "start": 2539,
                    "end": 2547
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2538,
                  "end": 2547
                }
              ],
              "start": 2525,
              "end": 2549
            }
          ],
          "start": 2524,
          "end": 2550
        },
        "start": 2522,
        "end": 2550
      },
      "declare": false,
      "start": 2511,
      "end": 2551
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T43",
        "optional": false,
        "typeAnnotation": null,
        "start": 2568,
        "end": 2571
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X2",
          "optional": false,
          "typeAnnotation": null,
          "start": 2574,
          "end": 2576
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2579,
                    "end": 2580
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNumberKeyword",
                      "start": 2582,
                      "end": 2588
                    },
                    "start": 2580,
                    "end": 2588
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2579,
                  "end": 2589
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2590,
                    "end": 2591
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 2593,
                      "end": 2599
                    },
                    "start": 2591,
                    "end": 2599
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2590,
                  "end": 2599
                }
              ],
              "start": 2577,
              "end": 2601
            }
          ],
          "start": 2576,
          "end": 2602
        },
        "start": 2574,
        "end": 2602
      },
      "declare": false,
      "start": 2563,
      "end": 2603
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T44",
        "optional": false,
        "typeAnnotation": null,
        "start": 2629,
        "end": 2632
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X2",
          "optional": false,
          "typeAnnotation": null,
          "start": 2635,
          "end": 2637
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2640,
                    "end": 2641
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNumberKeyword",
                      "start": 2643,
                      "end": 2649
                    },
                    "start": 2641,
                    "end": 2649
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2640,
                  "end": 2650
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2651,
                    "end": 2652
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 2654,
                      "end": 2660
                    },
                    "start": 2652,
                    "end": 2660
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2651,
                  "end": 2661
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2662,
                    "end": 2663
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 2665,
                      "end": 2672
                    },
                    "start": 2663,
                    "end": 2672
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2662,
                  "end": 2672
                }
              ],
              "start": 2638,
              "end": 2674
            }
          ],
          "start": 2637,
          "end": 2675
        },
        "start": 2635,
        "end": 2675
      },
      "declare": false,
      "start": 2624,
      "end": 2676
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "X3",
        "optional": false,
        "typeAnnotation": null,
        "start": 2703,
        "end": 2705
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
              "start": 2706,
              "end": 2707
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 2706,
            "end": 2707
          }
        ],
        "start": 2705,
        "end": 2708
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 2711,
            "end": 2712
          },
          "typeArguments": null,
          "start": 2711,
          "end": 2712
        },
        "extendsType": {
          "type": "TSTypeLiteral",
          "members": [
            {
              "type": "TSPropertySignature",
              "computed": false,
              "optional": false,
              "readonly": false,
              "key": {
                "type": "Identifier",
                "decorators": [],
                "name": "a",
                "optional": false,
                "typeAnnotation": null,
                "start": 2723,
                "end": 2724
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSFunctionType",
                  "typeParameters": null,
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSInferType",
                          "typeParameter": {
                            "type": "TSTypeParameter",
                            "name": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "U",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 2736,
                              "end": 2737
                            },
                            "constraint": null,
                            "default": null,
                            "in": false,
                            "out": false,
                            "const": false,
                            "start": 2736,
                            "end": 2737
                          },
                          "start": 2730,
                          "end": 2737
                        },
                        "start": 2728,
                        "end": 2737
                      },
                      "start": 2727,
                      "end": 2737
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSVoidKeyword",
                      "start": 2742,
                      "end": 2746
                    },
                    "start": 2739,
                    "end": 2746
                  },
                  "start": 2726,
                  "end": 2746
                },
                "start": 2724,
                "end": 2746
              },
              "accessibility": null,
              "static": false,
              "start": 2723,
              "end": 2747
            },
            {
              "type": "TSPropertySignature",
              "computed": false,
              "optional": false,
              "readonly": false,
              "key": {
                "type": "Identifier",
                "decorators": [],
                "name": "b",
                "optional": false,
                "typeAnnotation": null,
                "start": 2748,
                "end": 2749
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSFunctionType",
                  "typeParameters": null,
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSInferType",
                          "typeParameter": {
                            "type": "TSTypeParameter",
                            "name": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "U",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 2761,
                              "end": 2762
                            },
                            "constraint": null,
                            "default": null,
                            "in": false,
                            "out": false,
                            "const": false,
                            "start": 2761,
                            "end": 2762
                          },
                          "start": 2755,
                          "end": 2762
                        },
                        "start": 2753,
                        "end": 2762
                      },
                      "start": 2752,
                      "end": 2762
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSVoidKeyword",
                      "start": 2767,
                      "end": 2771
                    },
                    "start": 2764,
                    "end": 2771
                  },
                  "start": 2751,
                  "end": 2771
                },
                "start": 2749,
                "end": 2771
              },
              "accessibility": null,
              "static": false,
              "start": 2748,
              "end": 2771
            }
          ],
          "start": 2721,
          "end": 2773
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "U",
            "optional": false,
            "typeAnnotation": null,
            "start": 2776,
            "end": 2777
          },
          "typeArguments": null,
          "start": 2776,
          "end": 2777
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 2780,
          "end": 2785
        },
        "start": 2711,
        "end": 2785
      },
      "declare": false,
      "start": 2698,
      "end": 2786
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T50",
        "optional": false,
        "typeAnnotation": null,
        "start": 2793,
        "end": 2796
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X3",
          "optional": false,
          "typeAnnotation": null,
          "start": 2799,
          "end": 2801
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [],
              "start": 2802,
              "end": 2804
            }
          ],
          "start": 2801,
          "end": 2805
        },
        "start": 2799,
        "end": 2805
      },
      "declare": false,
      "start": 2788,
      "end": 2806
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T51",
        "optional": false,
        "typeAnnotation": null,
        "start": 2822,
        "end": 2825
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X3",
          "optional": false,
          "typeAnnotation": null,
          "start": 2828,
          "end": 2830
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2833,
                    "end": 2834
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
                      "params": [
                        {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "x",
                          "optional": false,
                          "typeAnnotation": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSStringKeyword",
                              "start": 2840,
                              "end": 2846
                            },
                            "start": 2838,
                            "end": 2846
                          },
                          "start": 2837,
                          "end": 2846
                        }
                      ],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 2851,
                          "end": 2855
                        },
                        "start": 2848,
                        "end": 2855
                      },
                      "start": 2836,
                      "end": 2855
                    },
                    "start": 2834,
                    "end": 2855
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2833,
                  "end": 2855
                }
              ],
              "start": 2831,
              "end": 2857
            }
          ],
          "start": 2830,
          "end": 2858
        },
        "start": 2828,
        "end": 2858
      },
      "declare": false,
      "start": 2817,
      "end": 2859
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T52",
        "optional": false,
        "typeAnnotation": null,
        "start": 2875,
        "end": 2878
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X3",
          "optional": false,
          "typeAnnotation": null,
          "start": 2881,
          "end": 2883
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2886,
                    "end": 2887
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
                      "params": [
                        {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "x",
                          "optional": false,
                          "typeAnnotation": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSStringKeyword",
                              "start": 2893,
                              "end": 2899
                            },
                            "start": 2891,
                            "end": 2899
                          },
                          "start": 2890,
                          "end": 2899
                        }
                      ],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 2904,
                          "end": 2908
                        },
                        "start": 2901,
                        "end": 2908
                      },
                      "start": 2889,
                      "end": 2908
                    },
                    "start": 2887,
                    "end": 2908
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2886,
                  "end": 2909
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2910,
                    "end": 2911
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
                      "params": [
                        {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "x",
                          "optional": false,
                          "typeAnnotation": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSStringKeyword",
                              "start": 2917,
                              "end": 2923
                            },
                            "start": 2915,
                            "end": 2923
                          },
                          "start": 2914,
                          "end": 2923
                        }
                      ],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 2928,
                          "end": 2932
                        },
                        "start": 2925,
                        "end": 2932
                      },
                      "start": 2913,
                      "end": 2932
                    },
                    "start": 2911,
                    "end": 2932
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2910,
                  "end": 2932
                }
              ],
              "start": 2884,
              "end": 2934
            }
          ],
          "start": 2883,
          "end": 2935
        },
        "start": 2881,
        "end": 2935
      },
      "declare": false,
      "start": 2870,
      "end": 2936
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T53",
        "optional": false,
        "typeAnnotation": null,
        "start": 2953,
        "end": 2956
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X3",
          "optional": false,
          "typeAnnotation": null,
          "start": 2959,
          "end": 2961
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2964,
                    "end": 2965
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
                      "params": [
                        {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "x",
                          "optional": false,
                          "typeAnnotation": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSNumberKeyword",
                              "start": 2971,
                              "end": 2977
                            },
                            "start": 2969,
                            "end": 2977
                          },
                          "start": 2968,
                          "end": 2977
                        }
                      ],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 2982,
                          "end": 2986
                        },
                        "start": 2979,
                        "end": 2986
                      },
                      "start": 2967,
                      "end": 2986
                    },
                    "start": 2965,
                    "end": 2986
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2964,
                  "end": 2987
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2988,
                    "end": 2989
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
                      "params": [
                        {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "x",
                          "optional": false,
                          "typeAnnotation": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSStringKeyword",
                              "start": 2995,
                              "end": 3001
                            },
                            "start": 2993,
                            "end": 3001
                          },
                          "start": 2992,
                          "end": 3001
                        }
                      ],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 3006,
                          "end": 3010
                        },
                        "start": 3003,
                        "end": 3010
                      },
                      "start": 2991,
                      "end": 3010
                    },
                    "start": 2989,
                    "end": 3010
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2988,
                  "end": 3010
                }
              ],
              "start": 2962,
              "end": 3012
            }
          ],
          "start": 2961,
          "end": 3013
        },
        "start": 2959,
        "end": 3013
      },
      "declare": false,
      "start": 2948,
      "end": 3014
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T54",
        "optional": false,
        "typeAnnotation": null,
        "start": 3030,
        "end": 3033
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "X3",
          "optional": false,
          "typeAnnotation": null,
          "start": 3036,
          "end": 3038
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3041,
                    "end": 3042
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
                      "params": [
                        {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "x",
                          "optional": false,
                          "typeAnnotation": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSNumberKeyword",
                              "start": 3048,
                              "end": 3054
                            },
                            "start": 3046,
                            "end": 3054
                          },
                          "start": 3045,
                          "end": 3054
                        }
                      ],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 3059,
                          "end": 3063
                        },
                        "start": 3056,
                        "end": 3063
                      },
                      "start": 3044,
                      "end": 3063
                    },
                    "start": 3042,
                    "end": 3063
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 3041,
                  "end": 3064
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3065,
                    "end": 3066
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
                      "params": [],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 3074,
                          "end": 3078
                        },
                        "start": 3071,
                        "end": 3078
                      },
                      "start": 3068,
                      "end": 3078
                    },
                    "start": 3066,
                    "end": 3078
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 3065,
                  "end": 3078
                }
              ],
              "start": 3039,
              "end": 3080
            }
          ],
          "start": 3038,
          "end": 3081
        },
        "start": 3036,
        "end": 3081
      },
      "declare": false,
      "start": 3025,
      "end": 3082
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T60",
        "optional": false,
        "typeAnnotation": null,
        "start": 3100,
        "end": 3103
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSInferType",
        "typeParameter": {
          "type": "TSTypeParameter",
          "name": {
            "type": "Identifier",
            "decorators": [],
            "name": "U",
            "optional": false,
            "typeAnnotation": null,
            "start": 3112,
            "end": 3113
          },
          "constraint": null,
          "default": null,
          "in": false,
          "out": false,
          "const": false,
          "start": 3112,
          "end": 3113
        },
        "start": 3106,
        "end": 3113
      },
      "declare": false,
      "start": 3095,
      "end": 3114
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T61",
        "optional": false,
        "typeAnnotation": null,
        "start": 3130,
        "end": 3133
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
              "start": 3134,
              "end": 3135
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3134,
            "end": 3135
          }
        ],
        "start": 3133,
        "end": 3136
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSInferType",
          "typeParameter": {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 3146,
              "end": 3147
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3146,
            "end": 3147
          },
          "start": 3140,
          "end": 3147
        },
        "extendsType": {
          "type": "TSInferType",
          "typeParameter": {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 3163,
              "end": 3164
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3163,
            "end": 3164
          },
          "start": 3157,
          "end": 3164
        },
        "trueType": {
          "type": "TSInferType",
          "typeParameter": {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "C",
              "optional": false,
              "typeAnnotation": null,
              "start": 3173,
              "end": 3174
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3173,
            "end": 3174
          },
          "start": 3167,
          "end": 3174
        },
        "falseType": {
          "type": "TSInferType",
          "typeParameter": {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "D",
              "optional": false,
              "typeAnnotation": null,
              "start": 3183,
              "end": 3184
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3183,
            "end": 3184
          },
          "start": 3177,
          "end": 3184
        },
        "start": 3139,
        "end": 3184
      },
      "declare": false,
      "start": 3125,
      "end": 3185
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T62",
        "optional": false,
        "typeAnnotation": null,
        "start": 3201,
        "end": 3204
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
              "start": 3205,
              "end": 3206
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3205,
            "end": 3206
          }
        ],
        "start": 3204,
        "end": 3207
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "U",
            "optional": false,
            "typeAnnotation": null,
            "start": 3210,
            "end": 3211
          },
          "typeArguments": null,
          "start": 3210,
          "end": 3211
        },
        "extendsType": {
          "type": "TSArrayType",
          "elementType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 3227,
                "end": 3228
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 3227,
              "end": 3228
            },
            "start": 3221,
            "end": 3228
          },
          "start": 3220,
          "end": 3231
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "U",
            "optional": false,
            "typeAnnotation": null,
            "start": 3234,
            "end": 3235
          },
          "typeArguments": null,
          "start": 3234,
          "end": 3235
        },
        "falseType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "U",
            "optional": false,
            "typeAnnotation": null,
            "start": 3238,
            "end": 3239
          },
          "typeArguments": null,
          "start": 3238,
          "end": 3239
        },
        "start": 3210,
        "end": 3239
      },
      "declare": false,
      "start": 3196,
      "end": 3240
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T63",
        "optional": false,
        "typeAnnotation": null,
        "start": 3256,
        "end": 3259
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
              "start": 3260,
              "end": 3261
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3260,
            "end": 3261
          }
        ],
        "start": 3259,
        "end": 3262
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 3265,
            "end": 3266
          },
          "typeArguments": null,
          "start": 3265,
          "end": 3266
        },
        "extendsType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "A",
                "optional": false,
                "typeAnnotation": null,
                "start": 3283,
                "end": 3284
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 3283,
              "end": 3284
            },
            "start": 3277,
            "end": 3284
          },
          "extendsType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "B",
                "optional": false,
                "typeAnnotation": null,
                "start": 3300,
                "end": 3301
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 3300,
              "end": 3301
            },
            "start": 3294,
            "end": 3301
          },
          "trueType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "C",
                "optional": false,
                "typeAnnotation": null,
                "start": 3310,
                "end": 3311
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 3310,
              "end": 3311
            },
            "start": 3304,
            "end": 3311
          },
          "falseType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "D",
                "optional": false,
                "typeAnnotation": null,
                "start": 3320,
                "end": 3321
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 3320,
              "end": 3321
            },
            "start": 3314,
            "end": 3321
          },
          "start": 3276,
          "end": 3321
        },
        "trueType": {
          "type": "TSStringKeyword",
          "start": 3325,
          "end": 3331
        },
        "falseType": {
          "type": "TSNumberKeyword",
          "start": 3334,
          "end": 3340
        },
        "start": 3265,
        "end": 3340
      },
      "declare": false,
      "start": 3251,
      "end": 3341
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T70",
        "optional": false,
        "typeAnnotation": null,
        "start": 3348,
        "end": 3351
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
              "start": 3352,
              "end": 3353
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 3362,
              "end": 3368
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3352,
            "end": 3368
          }
        ],
        "start": 3351,
        "end": 3369
      },
      "typeAnnotation": {
        "type": "TSTypeLiteral",
        "members": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "x",
              "optional": false,
              "typeAnnotation": null,
              "start": 3374,
              "end": 3375
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3377,
                  "end": 3378
                },
                "typeArguments": null,
                "start": 3377,
                "end": 3378
              },
              "start": 3375,
              "end": 3378
            },
            "accessibility": null,
            "static": false,
            "start": 3374,
            "end": 3378
          }
        ],
        "start": 3372,
        "end": 3380
      },
      "declare": false,
      "start": 3343,
      "end": 3381
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T71",
        "optional": false,
        "typeAnnotation": null,
        "start": 3387,
        "end": 3390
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
              "start": 3391,
              "end": 3392
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3391,
            "end": 3392
          }
        ],
        "start": 3390,
        "end": 3393
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 3396,
            "end": 3397
          },
          "typeArguments": null,
          "start": 3396,
          "end": 3397
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T70",
            "optional": false,
            "typeAnnotation": null,
            "start": 3406,
            "end": 3409
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3416,
                    "end": 3417
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3416,
                  "end": 3417
                },
                "start": 3410,
                "end": 3417
              }
            ],
            "start": 3409,
            "end": 3418
          },
          "start": 3406,
          "end": 3418
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T70",
            "optional": false,
            "typeAnnotation": null,
            "start": 3421,
            "end": 3424
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3425,
                  "end": 3426
                },
                "typeArguments": null,
                "start": 3425,
                "end": 3426
              }
            ],
            "start": 3424,
            "end": 3427
          },
          "start": 3421,
          "end": 3427
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 3430,
          "end": 3435
        },
        "start": 3396,
        "end": 3435
      },
      "declare": false,
      "start": 3382,
      "end": 3436
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T72",
        "optional": false,
        "typeAnnotation": null,
        "start": 3443,
        "end": 3446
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
              "start": 3447,
              "end": 3448
            },
            "constraint": {
              "type": "TSNumberKeyword",
              "start": 3457,
              "end": 3463
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3447,
            "end": 3463
          }
        ],
        "start": 3446,
        "end": 3464
      },
      "typeAnnotation": {
        "type": "TSTypeLiteral",
        "members": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "y",
              "optional": false,
              "typeAnnotation": null,
              "start": 3469,
              "end": 3470
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3472,
                  "end": 3473
                },
                "typeArguments": null,
                "start": 3472,
                "end": 3473
              },
              "start": 3470,
              "end": 3473
            },
            "accessibility": null,
            "static": false,
            "start": 3469,
            "end": 3473
          }
        ],
        "start": 3467,
        "end": 3475
      },
      "declare": false,
      "start": 3438,
      "end": 3476
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T73",
        "optional": false,
        "typeAnnotation": null,
        "start": 3482,
        "end": 3485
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
              "start": 3486,
              "end": 3487
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3486,
            "end": 3487
          }
        ],
        "start": 3485,
        "end": 3488
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 3491,
            "end": 3492
          },
          "typeArguments": null,
          "start": 3491,
          "end": 3492
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T72",
            "optional": false,
            "typeAnnotation": null,
            "start": 3501,
            "end": 3504
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3511,
                    "end": 3512
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3511,
                  "end": 3512
                },
                "start": 3505,
                "end": 3512
              }
            ],
            "start": 3504,
            "end": 3513
          },
          "start": 3501,
          "end": 3513
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T70",
            "optional": false,
            "typeAnnotation": null,
            "start": 3516,
            "end": 3519
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3520,
                  "end": 3521
                },
                "typeArguments": null,
                "start": 3520,
                "end": 3521
              }
            ],
            "start": 3519,
            "end": 3522
          },
          "start": 3516,
          "end": 3522
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 3525,
          "end": 3530
        },
        "start": 3491,
        "end": 3530
      },
      "declare": false,
      "start": 3477,
      "end": 3531
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T74",
        "optional": false,
        "typeAnnotation": null,
        "start": 3548,
        "end": 3551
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
              "start": 3552,
              "end": 3553
            },
            "constraint": {
              "type": "TSNumberKeyword",
              "start": 3562,
              "end": 3568
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3552,
            "end": 3568
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 3570,
              "end": 3571
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 3580,
              "end": 3586
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3570,
            "end": 3586
          }
        ],
        "start": 3551,
        "end": 3587
      },
      "typeAnnotation": {
        "type": "TSTypeLiteral",
        "members": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "x",
              "optional": false,
              "typeAnnotation": null,
              "start": 3592,
              "end": 3593
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3595,
                  "end": 3596
                },
                "typeArguments": null,
                "start": 3595,
                "end": 3596
              },
              "start": 3593,
              "end": 3596
            },
            "accessibility": null,
            "static": false,
            "start": 3592,
            "end": 3597
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "y",
              "optional": false,
              "typeAnnotation": null,
              "start": 3598,
              "end": 3599
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3601,
                  "end": 3602
                },
                "typeArguments": null,
                "start": 3601,
                "end": 3602
              },
              "start": 3599,
              "end": 3602
            },
            "accessibility": null,
            "static": false,
            "start": 3598,
            "end": 3602
          }
        ],
        "start": 3590,
        "end": 3604
      },
      "declare": false,
      "start": 3543,
      "end": 3605
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T75",
        "optional": false,
        "typeAnnotation": null,
        "start": 3611,
        "end": 3614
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
              "start": 3615,
              "end": 3616
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3615,
            "end": 3616
          }
        ],
        "start": 3614,
        "end": 3617
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 3620,
            "end": 3621
          },
          "typeArguments": null,
          "start": 3620,
          "end": 3621
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T74",
            "optional": false,
            "typeAnnotation": null,
            "start": 3630,
            "end": 3633
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3640,
                    "end": 3641
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3640,
                  "end": 3641
                },
                "start": 3634,
                "end": 3641
              },
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3649,
                    "end": 3650
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3649,
                  "end": 3650
                },
                "start": 3643,
                "end": 3650
              }
            ],
            "start": 3633,
            "end": 3651
          },
          "start": 3630,
          "end": 3651
        },
        "trueType": {
          "type": "TSUnionType",
          "types": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T70",
                "optional": false,
                "typeAnnotation": null,
                "start": 3654,
                "end": 3657
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3658,
                      "end": 3659
                    },
                    "typeArguments": null,
                    "start": 3658,
                    "end": 3659
                  }
                ],
                "start": 3657,
                "end": 3660
              },
              "start": 3654,
              "end": 3660
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T72",
                "optional": false,
                "typeAnnotation": null,
                "start": 3663,
                "end": 3666
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3667,
                      "end": 3668
                    },
                    "typeArguments": null,
                    "start": 3667,
                    "end": 3668
                  }
                ],
                "start": 3666,
                "end": 3669
              },
              "start": 3663,
              "end": 3669
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T74",
                "optional": false,
                "typeAnnotation": null,
                "start": 3672,
                "end": 3675
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3676,
                      "end": 3677
                    },
                    "typeArguments": null,
                    "start": 3676,
                    "end": 3677
                  },
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3679,
                      "end": 3680
                    },
                    "typeArguments": null,
                    "start": 3679,
                    "end": 3680
                  }
                ],
                "start": 3675,
                "end": 3681
              },
              "start": 3672,
              "end": 3681
            }
          ],
          "start": 3654,
          "end": 3681
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 3684,
          "end": 3689
        },
        "start": 3620,
        "end": 3689
      },
      "declare": false,
      "start": 3606,
      "end": 3690
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T76",
        "optional": false,
        "typeAnnotation": null,
        "start": 3697,
        "end": 3700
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
              "start": 3701,
              "end": 3702
            },
            "constraint": {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3711,
                  "end": 3712
                },
                "typeArguments": null,
                "start": 3711,
                "end": 3712
              },
              "start": 3711,
              "end": 3714
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3701,
            "end": 3714
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 3716,
              "end": 3717
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 3726,
                "end": 3727
              },
              "typeArguments": null,
              "start": 3726,
              "end": 3727
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3716,
            "end": 3727
          }
        ],
        "start": 3700,
        "end": 3728
      },
      "typeAnnotation": {
        "type": "TSTypeLiteral",
        "members": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "x",
              "optional": false,
              "typeAnnotation": null,
              "start": 3733,
              "end": 3734
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3736,
                  "end": 3737
                },
                "typeArguments": null,
                "start": 3736,
                "end": 3737
              },
              "start": 3734,
              "end": 3737
            },
            "accessibility": null,
            "static": false,
            "start": 3733,
            "end": 3737
          }
        ],
        "start": 3731,
        "end": 3739
      },
      "declare": false,
      "start": 3692,
      "end": 3740
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T77",
        "optional": false,
        "typeAnnotation": null,
        "start": 3746,
        "end": 3749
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
              "start": 3750,
              "end": 3751
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3750,
            "end": 3751
          }
        ],
        "start": 3749,
        "end": 3752
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 3755,
            "end": 3756
          },
          "typeArguments": null,
          "start": 3755,
          "end": 3756
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T76",
            "optional": false,
            "typeAnnotation": null,
            "start": 3765,
            "end": 3768
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "X",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3775,
                    "end": 3776
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3775,
                  "end": 3776
                },
                "start": 3769,
                "end": 3776
              },
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Y",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3784,
                    "end": 3785
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3784,
                  "end": 3785
                },
                "start": 3778,
                "end": 3785
              }
            ],
            "start": 3768,
            "end": 3786
          },
          "start": 3765,
          "end": 3786
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T76",
            "optional": false,
            "typeAnnotation": null,
            "start": 3789,
            "end": 3792
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3793,
                  "end": 3794
                },
                "typeArguments": null,
                "start": 3793,
                "end": 3794
              },
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Y",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3796,
                  "end": 3797
                },
                "typeArguments": null,
                "start": 3796,
                "end": 3797
              }
            ],
            "start": 3792,
            "end": 3798
          },
          "start": 3789,
          "end": 3798
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 3801,
          "end": 3806
        },
        "start": 3755,
        "end": 3806
      },
      "declare": false,
      "start": 3741,
      "end": 3807
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T78",
        "optional": false,
        "typeAnnotation": null,
        "start": 3813,
        "end": 3816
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
              "start": 3817,
              "end": 3818
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3817,
            "end": 3818
          }
        ],
        "start": 3816,
        "end": 3819
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 3822,
            "end": 3823
          },
          "typeArguments": null,
          "start": 3822,
          "end": 3823
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T76",
            "optional": false,
            "typeAnnotation": null,
            "start": 3832,
            "end": 3835
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "X",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3842,
                    "end": 3843
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3842,
                  "end": 3843
                },
                "start": 3836,
                "end": 3843
              },
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "X",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3851,
                    "end": 3852
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3851,
                  "end": 3852
                },
                "start": 3845,
                "end": 3852
              }
            ],
            "start": 3835,
            "end": 3853
          },
          "start": 3832,
          "end": 3853
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T76",
            "optional": false,
            "typeAnnotation": null,
            "start": 3856,
            "end": 3859
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3860,
                  "end": 3861
                },
                "typeArguments": null,
                "start": 3860,
                "end": 3861
              },
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3863,
                  "end": 3864
                },
                "typeArguments": null,
                "start": 3863,
                "end": 3864
              }
            ],
            "start": 3859,
            "end": 3865
          },
          "start": 3856,
          "end": 3865
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 3868,
          "end": 3873
        },
        "start": 3822,
        "end": 3873
      },
      "declare": false,
      "start": 3808,
      "end": 3874
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Foo",
        "optional": false,
        "typeAnnotation": null,
        "start": 3881,
        "end": 3884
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
              "start": 3885,
              "end": 3886
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 3895,
              "end": 3901
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3885,
            "end": 3901
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 3903,
              "end": 3904
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 3913,
                "end": 3914
              },
              "typeArguments": null,
              "start": 3913,
              "end": 3914
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3903,
            "end": 3914
          }
        ],
        "start": 3884,
        "end": 3915
      },
      "typeAnnotation": {
        "type": "TSTupleType",
        "elementTypes": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 3919,
              "end": 3920
            },
            "typeArguments": null,
            "start": 3919,
            "end": 3920
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 3922,
              "end": 3923
            },
            "typeArguments": null,
            "start": 3922,
            "end": 3923
          }
        ],
        "start": 3918,
        "end": 3924
      },
      "declare": false,
      "start": 3876,
      "end": 3925
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Bar",
        "optional": false,
        "typeAnnotation": null,
        "start": 3931,
        "end": 3934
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
              "start": 3935,
              "end": 3936
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3935,
            "end": 3936
          }
        ],
        "start": 3934,
        "end": 3937
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 3940,
            "end": 3941
          },
          "typeArguments": null,
          "start": 3940,
          "end": 3941
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "Foo",
            "optional": false,
            "typeAnnotation": null,
            "start": 3950,
            "end": 3953
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "X",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3960,
                    "end": 3961
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3960,
                  "end": 3961
                },
                "start": 3954,
                "end": 3961
              },
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Y",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3969,
                    "end": 3970
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3969,
                  "end": 3970
                },
                "start": 3963,
                "end": 3970
              }
            ],
            "start": 3953,
            "end": 3971
          },
          "start": 3950,
          "end": 3971
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "Foo",
            "optional": false,
            "typeAnnotation": null,
            "start": 3974,
            "end": 3977
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3978,
                  "end": 3979
                },
                "typeArguments": null,
                "start": 3978,
                "end": 3979
              },
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Y",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3981,
                  "end": 3982
                },
                "typeArguments": null,
                "start": 3981,
                "end": 3982
              }
            ],
            "start": 3977,
            "end": 3983
          },
          "start": 3974,
          "end": 3983
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 3986,
          "end": 3991
        },
        "start": 3940,
        "end": 3991
      },
      "declare": false,
      "start": 3926,
      "end": 3992
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T90",
        "optional": false,
        "typeAnnotation": null,
        "start": 3999,
        "end": 4002
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Bar",
          "optional": false,
          "typeAnnotation": null,
          "start": 4005,
          "end": 4008
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTupleType",
              "elementTypes": [
                {
                  "type": "TSStringKeyword",
                  "start": 4010,
                  "end": 4016
                },
                {
                  "type": "TSStringKeyword",
                  "start": 4018,
                  "end": 4024
                }
              ],
              "start": 4009,
              "end": 4025
            }
          ],
          "start": 4008,
          "end": 4026
        },
        "start": 4005,
        "end": 4026
      },
      "declare": false,
      "start": 3994,
      "end": 4027
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T91",
        "optional": false,
        "typeAnnotation": null,
        "start": 4054,
        "end": 4057
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Bar",
          "optional": false,
          "typeAnnotation": null,
          "start": 4060,
          "end": 4063
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTupleType",
              "elementTypes": [
                {
                  "type": "TSStringKeyword",
                  "start": 4065,
                  "end": 4071
                },
                {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "a",
                    "raw": "\"a\"",
                    "start": 4073,
                    "end": 4076
                  },
                  "start": 4073,
                  "end": 4076
                }
              ],
              "start": 4064,
              "end": 4077
            }
          ],
          "start": 4063,
          "end": 4078
        },
        "start": 4060,
        "end": 4078
      },
      "declare": false,
      "start": 4049,
      "end": 4079
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T92",
        "optional": false,
        "typeAnnotation": null,
        "start": 4103,
        "end": 4106
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Bar",
          "optional": false,
          "typeAnnotation": null,
          "start": 4109,
          "end": 4112
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSIntersectionType",
              "types": [
                {
                  "type": "TSTupleType",
                  "elementTypes": [
                    {
                      "type": "TSStringKeyword",
                      "start": 4114,
                      "end": 4120
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "a",
                        "raw": "\"a\"",
                        "start": 4122,
                        "end": 4125
                      },
                      "start": 4122,
                      "end": 4125
                    }
                  ],
                  "start": 4113,
                  "end": 4126
                },
                {
                  "type": "TSTypeLiteral",
                  "members": [
                    {
                      "type": "TSPropertySignature",
                      "computed": false,
                      "optional": false,
                      "readonly": false,
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "x",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4131,
                        "end": 4132
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSStringKeyword",
                          "start": 4134,
                          "end": 4140
                        },
                        "start": 4132,
                        "end": 4140
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 4131,
                      "end": 4140
                    }
                  ],
                  "start": 4129,
                  "end": 4142
                }
              ],
              "start": 4113,
              "end": 4142
            }
          ],
          "start": 4112,
          "end": 4143
        },
        "start": 4109,
        "end": 4143
      },
      "declare": false,
      "start": 4098,
      "end": 4144
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T93",
        "optional": false,
        "typeAnnotation": null,
        "start": 4168,
        "end": 4171
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Bar",
          "optional": false,
          "typeAnnotation": null,
          "start": 4174,
          "end": 4177
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTupleType",
              "elementTypes": [
                {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "a",
                    "raw": "\"a\"",
                    "start": 4179,
                    "end": 4182
                  },
                  "start": 4179,
                  "end": 4182
                },
                {
                  "type": "TSStringKeyword",
                  "start": 4184,
                  "end": 4190
                }
              ],
              "start": 4178,
              "end": 4191
            }
          ],
          "start": 4177,
          "end": 4192
        },
        "start": 4174,
        "end": 4192
      },
      "declare": false,
      "start": 4163,
      "end": 4193
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T94",
        "optional": false,
        "typeAnnotation": null,
        "start": 4209,
        "end": 4212
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Bar",
          "optional": false,
          "typeAnnotation": null,
          "start": 4215,
          "end": 4218
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTupleType",
              "elementTypes": [
                {
                  "type": "TSNumberKeyword",
                  "start": 4220,
                  "end": 4226
                },
                {
                  "type": "TSNumberKeyword",
                  "start": 4228,
                  "end": 4234
                }
              ],
              "start": 4219,
              "end": 4235
            }
          ],
          "start": 4218,
          "end": 4236
        },
        "start": 4215,
        "end": 4236
      },
      "declare": false,
      "start": 4204,
      "end": 4237
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "JsonifiedObject",
        "optional": false,
        "typeAnnotation": null,
        "start": 4278,
        "end": 4293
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
              "start": 4294,
              "end": 4295
            },
            "constraint": {
              "type": "TSObjectKeyword",
              "start": 4304,
              "end": 4310
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 4294,
            "end": 4310
          }
        ],
        "start": 4293,
        "end": 4311
      },
      "typeAnnotation": {
        "type": "TSMappedType",
        "key": {
          "type": "Identifier",
          "decorators": [],
          "name": "K",
          "optional": false,
          "typeAnnotation": null,
          "start": 4317,
          "end": 4318
        },
        "constraint": {
          "type": "TSTypeOperator",
          "operator": "keyof",
          "typeAnnotation": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 4328,
              "end": 4329
            },
            "typeArguments": null,
            "start": 4328,
            "end": 4329
          },
          "start": 4322,
          "end": 4329
        },
        "nameType": null,
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "Jsonified",
            "optional": false,
            "typeAnnotation": null,
            "start": 4332,
            "end": 4341
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSIndexedAccessType",
                "objectType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "T",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 4342,
                    "end": 4343
                  },
                  "typeArguments": null,
                  "start": 4342,
                  "end": 4343
                },
                "indexType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "K",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 4344,
                    "end": 4345
                  },
                  "typeArguments": null,
                  "start": 4344,
                  "end": 4345
                },
                "start": 4342,
                "end": 4346
              }
            ],
            "start": 4341,
            "end": 4347
          },
          "start": 4332,
          "end": 4347
        },
        "optional": false,
        "readonly": null,
        "start": 4314,
        "end": 4349
      },
      "declare": false,
      "start": 4273,
      "end": 4350
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Jsonified",
        "optional": false,
        "typeAnnotation": null,
        "start": 4357,
        "end": 4366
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
              "start": 4367,
              "end": 4368
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 4367,
            "end": 4368
          }
        ],
        "start": 4366,
        "end": 4369
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 4376,
            "end": 4377
          },
          "typeArguments": null,
          "start": 4376,
          "end": 4377
        },
        "extendsType": {
          "type": "TSUnionType",
          "types": [
            {
              "type": "TSStringKeyword",
              "start": 4386,
              "end": 4392
            },
            {
              "type": "TSNumberKeyword",
              "start": 4395,
              "end": 4401
            },
            {
              "type": "TSBooleanKeyword",
              "start": 4404,
              "end": 4411
            },
            {
              "type": "TSNullKeyword",
              "start": 4414,
              "end": 4418
            }
          ],
          "start": 4386,
          "end": 4418
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 4421,
            "end": 4422
          },
          "typeArguments": null,
          "start": 4421,
          "end": 4422
        },
        "falseType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 4429,
              "end": 4430
            },
            "typeArguments": null,
            "start": 4429,
            "end": 4430
          },
          "extendsType": {
            "type": "TSUnionType",
            "types": [
              {
                "type": "TSUndefinedKeyword",
                "start": 4439,
                "end": 4448
              },
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Function",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4451,
                  "end": 4459
                },
                "typeArguments": null,
                "start": 4451,
                "end": 4459
              }
            ],
            "start": 4439,
            "end": 4459
          },
          "trueType": {
            "type": "TSNeverKeyword",
            "start": 4462,
            "end": 4467
          },
          "falseType": {
            "type": "TSConditionalType",
            "checkType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 4513,
                "end": 4514
              },
              "typeArguments": null,
              "start": 4513,
              "end": 4514
            },
            "extendsType": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "toJSON",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 4525,
                    "end": 4531
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSInferType",
                      "typeParameter": {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "R",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 4541,
                          "end": 4542
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 4541,
                        "end": 4542
                      },
                      "start": 4535,
                      "end": 4542
                    },
                    "start": 4533,
                    "end": 4542
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 4525,
                  "end": 4542
                }
              ],
              "start": 4523,
              "end": 4544
            },
            "trueType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R",
                "optional": false,
                "typeAnnotation": null,
                "start": 4547,
                "end": 4548
              },
              "typeArguments": null,
              "start": 4547,
              "end": 4548
            },
            "falseType": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4600,
                  "end": 4601
                },
                "typeArguments": null,
                "start": 4600,
                "end": 4601
              },
              "extendsType": {
                "type": "TSObjectKeyword",
                "start": 4610,
                "end": 4616
              },
              "trueType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "JsonifiedObject",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4619,
                  "end": 4634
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
                        "start": 4635,
                        "end": 4636
                      },
                      "typeArguments": null,
                      "start": 4635,
                      "end": 4636
                    }
                  ],
                  "start": 4634,
                  "end": 4637
                },
                "start": 4619,
                "end": 4637
              },
              "falseType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "what is this",
                  "raw": "\"what is this\"",
                  "start": 4644,
                  "end": 4658
                },
                "start": 4644,
                "end": 4658
              },
              "start": 4600,
              "end": 4658
            },
            "start": 4513,
            "end": 4658
          },
          "start": 4429,
          "end": 4658
        },
        "start": 4376,
        "end": 4658
      },
      "declare": false,
      "start": 4352,
      "end": 4659
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Example",
        "optional": false,
        "typeAnnotation": null,
        "start": 4666,
        "end": 4673
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeLiteral",
        "members": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "str",
              "optional": false,
              "typeAnnotation": null,
              "start": 4682,
              "end": 4685
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "literalstring",
                  "raw": "\"literalstring\"",
                  "start": 4687,
                  "end": 4702
                },
                "start": 4687,
                "end": 4702
              },
              "start": 4685,
              "end": 4702
            },
            "accessibility": null,
            "static": false,
            "start": 4682,
            "end": 4703
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "fn",
              "optional": false,
              "typeAnnotation": null,
              "start": 4708,
              "end": 4710
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSFunctionType",
                "typeParameters": null,
                "params": [],
                "returnType": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSVoidKeyword",
                    "start": 4718,
                    "end": 4722
                  },
                  "start": 4715,
                  "end": 4722
                },
                "start": 4712,
                "end": 4722
              },
              "start": 4710,
              "end": 4722
            },
            "accessibility": null,
            "static": false,
            "start": 4708,
            "end": 4723
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "date",
              "optional": false,
              "typeAnnotation": null,
              "start": 4728,
              "end": 4732
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Date",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4734,
                  "end": 4738
                },
                "typeArguments": null,
                "start": 4734,
                "end": 4738
              },
              "start": 4732,
              "end": 4738
            },
            "accessibility": null,
            "static": false,
            "start": 4728,
            "end": 4739
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "customClass",
              "optional": false,
              "typeAnnotation": null,
              "start": 4744,
              "end": 4755
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "MyClass",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4757,
                  "end": 4764
                },
                "typeArguments": null,
                "start": 4757,
                "end": 4764
              },
              "start": 4755,
              "end": 4764
            },
            "accessibility": null,
            "static": false,
            "start": 4744,
            "end": 4765
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "obj",
              "optional": false,
              "typeAnnotation": null,
              "start": 4770,
              "end": 4773
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "prop",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 4785,
                      "end": 4789
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "property",
                          "raw": "\"property\"",
                          "start": 4791,
                          "end": 4801
                        },
                        "start": 4791,
                        "end": 4801
                      },
                      "start": 4789,
                      "end": 4801
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 4785,
                    "end": 4802
                  },
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "clz",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 4811,
                      "end": 4814
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "MyClass",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 4816,
                          "end": 4823
                        },
                        "typeArguments": null,
                        "start": 4816,
                        "end": 4823
                      },
                      "start": 4814,
                      "end": 4823
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 4811,
                    "end": 4824
                  },
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "nested",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 4833,
                      "end": 4839
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeLiteral",
                        "members": [
                          {
                            "type": "TSPropertySignature",
                            "computed": false,
                            "optional": false,
                            "readonly": false,
                            "key": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "attr",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 4843,
                              "end": 4847
                            },
                            "typeAnnotation": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "Date",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 4849,
                                  "end": 4853
                                },
                                "typeArguments": null,
                                "start": 4849,
                                "end": 4853
                              },
                              "start": 4847,
                              "end": 4853
                            },
                            "accessibility": null,
                            "static": false,
                            "start": 4843,
                            "end": 4853
                          }
                        ],
                        "start": 4841,
                        "end": 4855
                      },
                      "start": 4839,
                      "end": 4855
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 4833,
                    "end": 4855
                  }
                ],
                "start": 4775,
                "end": 4861
              },
              "start": 4773,
              "end": 4861
            },
            "accessibility": null,
            "static": false,
            "start": 4770,
            "end": 4862
          }
        ],
        "start": 4676,
        "end": 4864
      },
      "declare": false,
      "start": 4661,
      "end": 4864
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "MyClass",
        "optional": false,
        "typeAnnotation": null,
        "start": 4880,
        "end": 4887
      },
      "typeParameters": null,
      "superClass": null,
      "superTypeArguments": null,
      "implements": [],
      "body": {
        "type": "ClassBody",
        "body": [
          {
            "type": "MethodDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "toJSON",
              "optional": false,
              "typeAnnotation": null,
              "start": 4894,
              "end": 4900
            },
            "value": {
              "type": "TSEmptyBodyFunctionExpression",
              "id": null,
              "generator": false,
              "async": false,
              "declare": false,
              "typeParameters": null,
              "params": [],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "correct",
                    "raw": "\"correct\"",
                    "start": 4904,
                    "end": 4913
                  },
                  "start": 4904,
                  "end": 4913
                },
                "start": 4902,
                "end": 4913
              },
              "body": null,
              "expression": false,
              "start": 4900,
              "end": 4914
            },
            "kind": "method",
            "computed": false,
            "static": false,
            "override": false,
            "optional": false,
            "accessibility": null,
            "start": 4894,
            "end": 4914
          }
        ],
        "start": 4888,
        "end": 4916
      },
      "abstract": false,
      "declare": true,
      "start": 4866,
      "end": 4916
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "JsonifiedExample",
        "optional": false,
        "typeAnnotation": null,
        "start": 4923,
        "end": 4939
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Jsonified",
          "optional": false,
          "typeAnnotation": null,
          "start": 4942,
          "end": 4951
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Example",
                "optional": false,
                "typeAnnotation": null,
                "start": 4952,
                "end": 4959
              },
              "typeArguments": null,
              "start": 4952,
              "end": 4959
            }
          ],
          "start": 4951,
          "end": 4960
        },
        "start": 4942,
        "end": 4960
      },
      "declare": false,
      "start": 4918,
      "end": 4961
    },
    {
      "type": "VariableDeclaration",
      "kind": "let",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "ex",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "JsonifiedExample",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4978,
                  "end": 4994
                },
                "typeArguments": null,
                "start": 4978,
                "end": 4994
              },
              "start": 4976,
              "end": 4994
            },
            "start": 4974,
            "end": 4994
          },
          "init": null,
          "definite": false,
          "start": 4974,
          "end": 4994
        }
      ],
      "declare": true,
      "start": 4962,
      "end": 4995
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "z1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "correct",
                  "raw": "\"correct\"",
                  "start": 5006,
                  "end": 5015
                },
                "start": 5006,
                "end": 5015
              },
              "start": 5004,
              "end": 5015
            },
            "start": 5002,
            "end": 5015
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "ex",
              "optional": false,
              "typeAnnotation": null,
              "start": 5018,
              "end": 5020
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "customClass",
              "optional": false,
              "typeAnnotation": null,
              "start": 5021,
              "end": 5032
            },
            "optional": false,
            "computed": false,
            "start": 5018,
            "end": 5032
          },
          "definite": false,
          "start": 5002,
          "end": 5032
        }
      ],
      "declare": false,
      "start": 4996,
      "end": 5033
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "z2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSStringKeyword",
                "start": 5044,
                "end": 5050
              },
              "start": 5042,
              "end": 5050
            },
            "start": 5040,
            "end": 5050
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "MemberExpression",
              "object": {
                "type": "MemberExpression",
                "object": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ex",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 5053,
                  "end": 5055
                },
                "property": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "obj",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 5056,
                  "end": 5059
                },
                "optional": false,
                "computed": false,
                "start": 5053,
                "end": 5059
              },
              "property": {
                "type": "Identifier",
                "decorators": [],
                "name": "nested",
                "optional": false,
                "typeAnnotation": null,
                "start": 5060,
                "end": 5066
              },
              "optional": false,
              "computed": false,
              "start": 5053,
              "end": 5066
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "attr",
              "optional": false,
              "typeAnnotation": null,
              "start": 5067,
              "end": 5071
            },
            "optional": false,
            "computed": false,
            "start": 5053,
            "end": 5071
          },
          "definite": false,
          "start": 5040,
          "end": 5071
        }
      ],
      "declare": false,
      "start": 5034,
      "end": 5072
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "A1",
        "optional": false,
        "typeAnnotation": null,
        "start": 5102,
        "end": 5104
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
              "start": 5105,
              "end": 5106
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5105,
            "end": 5106
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 5108,
              "end": 5109
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "A1",
                "optional": false,
                "typeAnnotation": null,
                "start": 5118,
                "end": 5120
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSAnyKeyword",
                    "start": 5121,
                    "end": 5124
                  },
                  {
                    "type": "TSAnyKeyword",
                    "start": 5126,
                    "end": 5129
                  }
                ],
                "start": 5120,
                "end": 5130
              },
              "start": 5118,
              "end": 5130
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5108,
            "end": 5130
          }
        ],
        "start": 5104,
        "end": 5131
      },
      "typeAnnotation": {
        "type": "TSTupleType",
        "elementTypes": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 5135,
              "end": 5136
            },
            "typeArguments": null,
            "start": 5135,
            "end": 5136
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 5138,
              "end": 5139
            },
            "typeArguments": null,
            "start": 5138,
            "end": 5139
          }
        ],
        "start": 5134,
        "end": 5140
      },
      "declare": false,
      "start": 5097,
      "end": 5141
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "B1",
        "optional": false,
        "typeAnnotation": null,
        "start": 5147,
        "end": 5149
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 5150,
              "end": 5151
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5150,
            "end": 5151
          }
        ],
        "start": 5149,
        "end": 5152
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "S",
            "optional": false,
            "typeAnnotation": null,
            "start": 5155,
            "end": 5156
          },
          "typeArguments": null,
          "start": 5155,
          "end": 5156
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "A1",
            "optional": false,
            "typeAnnotation": null,
            "start": 5165,
            "end": 5167
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "T",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 5174,
                    "end": 5175
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 5174,
                  "end": 5175
                },
                "start": 5168,
                "end": 5175
              },
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 5183,
                    "end": 5184
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 5183,
                  "end": 5184
                },
                "start": 5177,
                "end": 5184
              }
            ],
            "start": 5167,
            "end": 5185
          },
          "start": 5165,
          "end": 5185
        },
        "trueType": {
          "type": "TSTupleType",
          "elementTypes": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 5189,
                "end": 5190
              },
              "typeArguments": null,
              "start": 5189,
              "end": 5190
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 5192,
                "end": 5193
              },
              "typeArguments": null,
              "start": 5192,
              "end": 5193
            }
          ],
          "start": 5188,
          "end": 5194
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 5197,
          "end": 5202
        },
        "start": 5155,
        "end": 5202
      },
      "declare": false,
      "start": 5142,
      "end": 5203
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "A2",
        "optional": false,
        "typeAnnotation": null,
        "start": 5210,
        "end": 5212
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
              "start": 5213,
              "end": 5214
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5213,
            "end": 5214
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 5216,
              "end": 5217
            },
            "constraint": {
              "type": "TSVoidKeyword",
              "start": 5226,
              "end": 5230
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5216,
            "end": 5230
          }
        ],
        "start": 5212,
        "end": 5231
      },
      "typeAnnotation": {
        "type": "TSTupleType",
        "elementTypes": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 5235,
              "end": 5236
            },
            "typeArguments": null,
            "start": 5235,
            "end": 5236
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 5238,
              "end": 5239
            },
            "typeArguments": null,
            "start": 5238,
            "end": 5239
          }
        ],
        "start": 5234,
        "end": 5240
      },
      "declare": false,
      "start": 5205,
      "end": 5241
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "B2",
        "optional": false,
        "typeAnnotation": null,
        "start": 5247,
        "end": 5249
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 5250,
              "end": 5251
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5250,
            "end": 5251
          }
        ],
        "start": 5249,
        "end": 5252
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "S",
            "optional": false,
            "typeAnnotation": null,
            "start": 5255,
            "end": 5256
          },
          "typeArguments": null,
          "start": 5255,
          "end": 5256
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "A2",
            "optional": false,
            "typeAnnotation": null,
            "start": 5265,
            "end": 5267
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "T",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 5274,
                    "end": 5275
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 5274,
                  "end": 5275
                },
                "start": 5268,
                "end": 5275
              },
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 5283,
                    "end": 5284
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 5283,
                  "end": 5284
                },
                "start": 5277,
                "end": 5284
              }
            ],
            "start": 5267,
            "end": 5285
          },
          "start": 5265,
          "end": 5285
        },
        "trueType": {
          "type": "TSTupleType",
          "elementTypes": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 5289,
                "end": 5290
              },
              "typeArguments": null,
              "start": 5289,
              "end": 5290
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 5292,
                "end": 5293
              },
              "typeArguments": null,
              "start": 5292,
              "end": 5293
            }
          ],
          "start": 5288,
          "end": 5294
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 5297,
          "end": 5302
        },
        "start": 5255,
        "end": 5302
      },
      "declare": false,
      "start": 5242,
      "end": 5303
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "C2",
        "optional": false,
        "typeAnnotation": null,
        "start": 5309,
        "end": 5311
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 5312,
              "end": 5313
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5312,
            "end": 5313
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 5315,
              "end": 5316
            },
            "constraint": {
              "type": "TSVoidKeyword",
              "start": 5325,
              "end": 5329
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5315,
            "end": 5329
          }
        ],
        "start": 5311,
        "end": 5330
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "S",
            "optional": false,
            "typeAnnotation": null,
            "start": 5333,
            "end": 5334
          },
          "typeArguments": null,
          "start": 5333,
          "end": 5334
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "A2",
            "optional": false,
            "typeAnnotation": null,
            "start": 5343,
            "end": 5345
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "T",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 5352,
                    "end": 5353
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 5352,
                  "end": 5353
                },
                "start": 5346,
                "end": 5353
              },
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 5355,
                  "end": 5356
                },
                "typeArguments": null,
                "start": 5355,
                "end": 5356
              }
            ],
            "start": 5345,
            "end": 5357
          },
          "start": 5343,
          "end": 5357
        },
        "trueType": {
          "type": "TSTupleType",
          "elementTypes": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 5361,
                "end": 5362
              },
              "typeArguments": null,
              "start": 5361,
              "end": 5362
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 5364,
                "end": 5365
              },
              "typeArguments": null,
              "start": 5364,
              "end": 5365
            }
          ],
          "start": 5360,
          "end": 5366
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 5369,
          "end": 5374
        },
        "start": 5333,
        "end": 5374
      },
      "declare": false,
      "start": 5304,
      "end": 5375
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "A",
        "optional": false,
        "typeAnnotation": null,
        "start": 5404,
        "end": 5405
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
              "start": 5406,
              "end": 5407
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5406,
            "end": 5407
          }
        ],
        "start": 5405,
        "end": 5408
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 5411,
            "end": 5412
          },
          "typeArguments": null,
          "start": 5411,
          "end": 5412
        },
        "extendsType": {
          "type": "TSStringKeyword",
          "start": 5421,
          "end": 5427
        },
        "trueType": {
          "type": "TSMappedType",
          "key": {
            "type": "Identifier",
            "decorators": [],
            "name": "P",
            "optional": false,
            "typeAnnotation": null,
            "start": 5433,
            "end": 5434
          },
          "constraint": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 5438,
              "end": 5439
            },
            "typeArguments": null,
            "start": 5438,
            "end": 5439
          },
          "nameType": null,
          "typeAnnotation": {
            "type": "TSVoidKeyword",
            "start": 5442,
            "end": 5446
          },
          "optional": false,
          "readonly": null,
          "start": 5430,
          "end": 5449
        },
        "falseType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 5452,
            "end": 5453
          },
          "typeArguments": null,
          "start": 5452,
          "end": 5453
        },
        "start": 5411,
        "end": 5453
      },
      "declare": false,
      "start": 5399,
      "end": 5454
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "B",
        "optional": false,
        "typeAnnotation": null,
        "start": 5460,
        "end": 5461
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
              "start": 5462,
              "end": 5463
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5462,
            "end": 5463
          }
        ],
        "start": 5461,
        "end": 5464
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSStringKeyword",
          "start": 5467,
          "end": 5473
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 5482,
            "end": 5483
          },
          "typeArguments": null,
          "start": 5482,
          "end": 5483
        },
        "trueType": {
          "type": "TSMappedType",
          "key": {
            "type": "Identifier",
            "decorators": [],
            "name": "P",
            "optional": false,
            "typeAnnotation": null,
            "start": 5489,
            "end": 5490
          },
          "constraint": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 5494,
              "end": 5495
            },
            "typeArguments": null,
            "start": 5494,
            "end": 5495
          },
          "nameType": null,
          "typeAnnotation": {
            "type": "TSVoidKeyword",
            "start": 5498,
            "end": 5502
          },
          "optional": false,
          "readonly": null,
          "start": 5486,
          "end": 5505
        },
        "falseType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 5508,
            "end": 5509
          },
          "typeArguments": null,
          "start": 5508,
          "end": 5509
        },
        "start": 5467,
        "end": 5509
      },
      "declare": false,
      "start": 5455,
      "end": 5510
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "MatchingKeys",
        "optional": false,
        "typeAnnotation": null,
        "start": 5549,
        "end": 5561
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
              "start": 5562,
              "end": 5563
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5562,
            "end": 5563
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 5565,
              "end": 5566
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5565,
            "end": 5566
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 5568,
              "end": 5569
            },
            "constraint": {
              "type": "TSTypeOperator",
              "operator": "keyof",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 5584,
                  "end": 5585
                },
                "typeArguments": null,
                "start": 5584,
                "end": 5585
              },
              "start": 5578,
              "end": 5585
            },
            "default": {
              "type": "TSTypeOperator",
              "operator": "keyof",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 5594,
                  "end": 5595
                },
                "typeArguments": null,
                "start": 5594,
                "end": 5595
              },
              "start": 5588,
              "end": 5595
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 5568,
            "end": 5595
          }
        ],
        "start": 5561,
        "end": 5596
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "K",
            "optional": false,
            "typeAnnotation": null,
            "start": 5603,
            "end": 5604
          },
          "typeArguments": null,
          "start": 5603,
          "end": 5604
        },
        "extendsType": {
          "type": "TSTypeOperator",
          "operator": "keyof",
          "typeAnnotation": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 5619,
              "end": 5620
            },
            "typeArguments": null,
            "start": 5619,
            "end": 5620
          },
          "start": 5613,
          "end": 5620
        },
        "trueType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 5623,
                "end": 5624
              },
              "typeArguments": null,
              "start": 5623,
              "end": 5624
            },
            "indexType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "K",
                "optional": false,
                "typeAnnotation": null,
                "start": 5625,
                "end": 5626
              },
              "typeArguments": null,
              "start": 5625,
              "end": 5626
            },
            "start": 5623,
            "end": 5627
          },
          "extendsType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 5636,
              "end": 5637
            },
            "typeArguments": null,
            "start": 5636,
            "end": 5637
          },
          "trueType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 5640,
              "end": 5641
            },
            "typeArguments": null,
            "start": 5640,
            "end": 5641
          },
          "falseType": {
            "type": "TSNeverKeyword",
            "start": 5644,
            "end": 5649
          },
          "start": 5623,
          "end": 5649
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 5652,
          "end": 5657
        },
        "start": 5603,
        "end": 5657
      },
      "declare": false,
      "start": 5544,
      "end": 5658
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "VoidKeys",
        "optional": false,
        "typeAnnotation": null,
        "start": 5665,
        "end": 5673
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
              "start": 5674,
              "end": 5675
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5674,
            "end": 5675
          }
        ],
        "start": 5673,
        "end": 5676
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "MatchingKeys",
          "optional": false,
          "typeAnnotation": null,
          "start": 5679,
          "end": 5691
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
                "start": 5692,
                "end": 5693
              },
              "typeArguments": null,
              "start": 5692,
              "end": 5693
            },
            {
              "type": "TSVoidKeyword",
              "start": 5695,
              "end": 5699
            }
          ],
          "start": 5691,
          "end": 5700
        },
        "start": 5679,
        "end": 5700
      },
      "declare": false,
      "start": 5660,
      "end": 5701
    },
    {
      "type": "TSInterfaceDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "test",
        "optional": false,
        "typeAnnotation": null,
        "start": 5713,
        "end": 5717
      },
      "typeParameters": null,
      "extends": [],
      "body": {
        "type": "TSInterfaceBody",
        "body": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "a",
              "optional": false,
              "typeAnnotation": null,
              "start": 5724,
              "end": 5725
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 1,
                  "raw": "1",
                  "start": 5727,
                  "end": 5728
                },
                "start": 5727,
                "end": 5728
              },
              "start": 5725,
              "end": 5728
            },
            "accessibility": null,
            "static": false,
            "start": 5724,
            "end": 5729
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "b",
              "optional": false,
              "typeAnnotation": null,
              "start": 5734,
              "end": 5735
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSVoidKeyword",
                "start": 5737,
                "end": 5741
              },
              "start": 5735,
              "end": 5741
            },
            "accessibility": null,
            "static": false,
            "start": 5734,
            "end": 5741
          }
        ],
        "start": 5718,
        "end": 5743
      },
      "declare": false,
      "start": 5703,
      "end": 5743
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T80",
        "optional": false,
        "typeAnnotation": null,
        "start": 5750,
        "end": 5753
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "MatchingKeys",
          "optional": false,
          "typeAnnotation": null,
          "start": 5756,
          "end": 5768
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "test",
                "optional": false,
                "typeAnnotation": null,
                "start": 5769,
                "end": 5773
              },
              "typeArguments": null,
              "start": 5769,
              "end": 5773
            },
            {
              "type": "TSVoidKeyword",
              "start": 5775,
              "end": 5779
            }
          ],
          "start": 5768,
          "end": 5780
        },
        "start": 5756,
        "end": 5780
      },
      "declare": false,
      "start": 5745,
      "end": 5781
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T81",
        "optional": false,
        "typeAnnotation": null,
        "start": 5787,
        "end": 5790
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "VoidKeys",
          "optional": false,
          "typeAnnotation": null,
          "start": 5793,
          "end": 5801
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "test",
                "optional": false,
                "typeAnnotation": null,
                "start": 5802,
                "end": 5806
              },
              "typeArguments": null,
              "start": 5802,
              "end": 5806
            }
          ],
          "start": 5801,
          "end": 5807
        },
        "start": 5793,
        "end": 5807
      },
      "declare": false,
      "start": 5782,
      "end": 5808
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "MustBeString",
        "optional": false,
        "typeAnnotation": null,
        "start": 5837,
        "end": 5849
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
              "start": 5850,
              "end": 5851
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 5860,
              "end": 5866
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5850,
            "end": 5866
          }
        ],
        "start": 5849,
        "end": 5867
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "T",
          "optional": false,
          "typeAnnotation": null,
          "start": 5870,
          "end": 5871
        },
        "typeArguments": null,
        "start": 5870,
        "end": 5871
      },
      "declare": false,
      "start": 5832,
      "end": 5872
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "EnsureIsString",
        "optional": false,
        "typeAnnotation": null,
        "start": 5878,
        "end": 5892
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
              "start": 5893,
              "end": 5894
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 5893,
            "end": 5894
          }
        ],
        "start": 5892,
        "end": 5895
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 5898,
            "end": 5899
          },
          "typeArguments": null,
          "start": 5898,
          "end": 5899
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "MustBeString",
            "optional": false,
            "typeAnnotation": null,
            "start": 5908,
            "end": 5920
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 5927,
                    "end": 5928
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 5927,
                  "end": 5928
                },
                "start": 5921,
                "end": 5928
              }
            ],
            "start": 5920,
            "end": 5929
          },
          "start": 5908,
          "end": 5929
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "U",
            "optional": false,
            "typeAnnotation": null,
            "start": 5932,
            "end": 5933
          },
          "typeArguments": null,
          "start": 5932,
          "end": 5933
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 5936,
          "end": 5941
        },
        "start": 5898,
        "end": 5941
      },
      "declare": false,
      "start": 5873,
      "end": 5942
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Test1",
        "optional": false,
        "typeAnnotation": null,
        "start": 5949,
        "end": 5954
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "EnsureIsString",
          "optional": false,
          "typeAnnotation": null,
          "start": 5957,
          "end": 5971
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "hello",
                "raw": "\"hello\"",
                "start": 5972,
                "end": 5979
              },
              "start": 5972,
              "end": 5979
            }
          ],
          "start": 5971,
          "end": 5980
        },
        "start": 5957,
        "end": 5980
      },
      "declare": false,
      "start": 5944,
      "end": 5981
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Test2",
        "optional": false,
        "typeAnnotation": null,
        "start": 5999,
        "end": 6004
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "EnsureIsString",
          "optional": false,
          "typeAnnotation": null,
          "start": 6007,
          "end": 6021
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": 42,
                "raw": "42",
                "start": 6022,
                "end": 6024
              },
              "start": 6022,
              "end": 6024
            }
          ],
          "start": 6021,
          "end": 6025
        },
        "start": 6007,
        "end": 6025
      },
      "declare": false,
      "start": 5994,
      "end": 6026
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "invoker",
        "optional": false,
        "typeAnnotation": null,
        "start": 6070,
        "end": 6077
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
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 6079,
              "end": 6080
            },
            "constraint": {
              "type": "TSUnionType",
              "types": [
                {
                  "type": "TSStringKeyword",
                  "start": 6089,
                  "end": 6095
                },
                {
                  "type": "TSNumberKeyword",
                  "start": 6098,
                  "end": 6104
                },
                {
                  "type": "TSSymbolKeyword",
                  "start": 6107,
                  "end": 6113
                }
              ],
              "start": 6089,
              "end": 6113
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6079,
            "end": 6113
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 6115,
              "end": 6116
            },
            "constraint": {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSAnyKeyword",
                "start": 6125,
                "end": 6128
              },
              "start": 6125,
              "end": 6130
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6115,
            "end": 6130
          }
        ],
        "start": 6078,
        "end": 6131
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "key",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "K",
                "optional": false,
                "typeAnnotation": null,
                "start": 6138,
                "end": 6139
              },
              "typeArguments": null,
              "start": 6138,
              "end": 6139
            },
            "start": 6136,
            "end": 6139
          },
          "start": 6133,
          "end": 6139
        },
        {
          "type": "RestElement",
          "decorators": [],
          "argument": {
            "type": "Identifier",
            "decorators": [],
            "name": "args",
            "optional": false,
            "typeAnnotation": null,
            "start": 6144,
            "end": 6148
          },
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "A",
                "optional": false,
                "typeAnnotation": null,
                "start": 6150,
                "end": 6151
              },
              "typeArguments": null,
              "start": 6150,
              "end": 6151
            },
            "start": 6148,
            "end": 6151
          },
          "value": null,
          "start": 6141,
          "end": 6151
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "ReturnStatement",
            "argument": {
              "type": "ArrowFunctionExpression",
              "expression": true,
              "async": false,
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
                      "start": 6167,
                      "end": 6168
                    },
                    "constraint": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Record",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 6177,
                        "end": 6183
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "K",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 6184,
                              "end": 6185
                            },
                            "typeArguments": null,
                            "start": 6184,
                            "end": 6185
                          },
                          {
                            "type": "TSFunctionType",
                            "typeParameters": null,
                            "params": [
                              {
                                "type": "RestElement",
                                "decorators": [],
                                "argument": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "args",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 6191,
                                  "end": 6195
                                },
                                "optional": false,
                                "typeAnnotation": {
                                  "type": "TSTypeAnnotation",
                                  "typeAnnotation": {
                                    "type": "TSTypeReference",
                                    "typeName": {
                                      "type": "Identifier",
                                      "decorators": [],
                                      "name": "A",
                                      "optional": false,
                                      "typeAnnotation": null,
                                      "start": 6197,
                                      "end": 6198
                                    },
                                    "typeArguments": null,
                                    "start": 6197,
                                    "end": 6198
                                  },
                                  "start": 6195,
                                  "end": 6198
                                },
                                "value": null,
                                "start": 6188,
                                "end": 6198
                              }
                            ],
                            "returnType": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSAnyKeyword",
                                "start": 6203,
                                "end": 6206
                              },
                              "start": 6200,
                              "end": 6206
                            },
                            "start": 6187,
                            "end": 6206
                          }
                        ],
                        "start": 6183,
                        "end": 6207
                      },
                      "start": 6177,
                      "end": 6207
                    },
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 6167,
                    "end": 6207
                  }
                ],
                "start": 6166,
                "end": 6208
              },
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "obj",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "T",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 6215,
                        "end": 6216
                      },
                      "typeArguments": null,
                      "start": 6215,
                      "end": 6216
                    },
                    "start": 6213,
                    "end": 6216
                  },
                  "start": 6210,
                  "end": 6216
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ReturnType",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 6219,
                    "end": 6229
                  },
                  "typeArguments": {
                    "type": "TSTypeParameterInstantiation",
                    "params": [
                      {
                        "type": "TSIndexedAccessType",
                        "objectType": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "T",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 6230,
                            "end": 6231
                          },
                          "typeArguments": null,
                          "start": 6230,
                          "end": 6231
                        },
                        "indexType": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "K",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 6232,
                            "end": 6233
                          },
                          "typeArguments": null,
                          "start": 6232,
                          "end": 6233
                        },
                        "start": 6230,
                        "end": 6234
                      }
                    ],
                    "start": 6229,
                    "end": 6235
                  },
                  "start": 6219,
                  "end": 6235
                },
                "start": 6217,
                "end": 6235
              },
              "body": {
                "type": "CallExpression",
                "callee": {
                  "type": "MemberExpression",
                  "object": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "obj",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 6239,
                    "end": 6242
                  },
                  "property": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "key",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 6243,
                    "end": 6246
                  },
                  "optional": false,
                  "computed": true,
                  "start": 6239,
                  "end": 6247
                },
                "typeArguments": null,
                "arguments": [
                  {
                    "type": "SpreadElement",
                    "argument": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "args",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 6251,
                      "end": 6255
                    },
                    "start": 6248,
                    "end": 6255
                  }
                ],
                "optional": false,
                "start": 6239,
                "end": 6256
              },
              "id": null,
              "generator": false,
              "start": 6166,
              "end": 6256
            },
            "start": 6159,
            "end": 6256
          }
        ],
        "start": 6153,
        "end": 6258
      },
      "expression": false,
      "start": 6061,
      "end": 6258
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "result",
            "optional": false,
            "typeAnnotation": null,
            "start": 6266,
            "end": 6272
          },
          "init": {
            "type": "CallExpression",
            "callee": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "invoker",
                "optional": false,
                "typeAnnotation": null,
                "start": 6275,
                "end": 6282
              },
              "typeArguments": null,
              "arguments": [
                {
                  "type": "Literal",
                  "value": "test",
                  "raw": "'test'",
                  "start": 6283,
                  "end": 6289
                },
                {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 6291,
                  "end": 6295
                }
              ],
              "optional": false,
              "start": 6275,
              "end": 6296
            },
            "typeArguments": null,
            "arguments": [
              {
                "type": "ObjectExpression",
                "properties": [
                  {
                    "type": "Property",
                    "kind": "init",
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "test",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 6299,
                      "end": 6303
                    },
                    "value": {
                      "type": "ArrowFunctionExpression",
                      "expression": true,
                      "async": false,
                      "typeParameters": null,
                      "params": [
                        {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "a",
                          "optional": false,
                          "typeAnnotation": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSBooleanKeyword",
                              "start": 6309,
                              "end": 6316
                            },
                            "start": 6307,
                            "end": 6316
                          },
                          "start": 6306,
                          "end": 6316
                        }
                      ],
                      "returnType": null,
                      "body": {
                        "type": "Literal",
                        "value": 123,
                        "raw": "123",
                        "start": 6321,
                        "end": 6324
                      },
                      "id": null,
                      "generator": false,
                      "start": 6305,
                      "end": 6324
                    },
                    "method": false,
                    "shorthand": false,
                    "computed": false,
                    "optional": false,
                    "start": 6299,
                    "end": 6324
                  }
                ],
                "start": 6297,
                "end": 6326
              }
            ],
            "optional": false,
            "start": 6275,
            "end": 6327
          },
          "definite": false,
          "start": 6266,
          "end": 6327
        }
      ],
      "declare": false,
      "start": 6260,
      "end": 6327
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Foo2",
        "optional": false,
        "typeAnnotation": null,
        "start": 6334,
        "end": 6338
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 6339,
              "end": 6340
            },
            "constraint": {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSAnyKeyword",
                "start": 6349,
                "end": 6352
              },
              "start": 6349,
              "end": 6354
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6339,
            "end": 6354
          }
        ],
        "start": 6338,
        "end": 6355
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "ReturnType",
          "optional": false,
          "typeAnnotation": null,
          "start": 6358,
          "end": 6368
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "RestElement",
                  "decorators": [],
                  "argument": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "args",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 6373,
                    "end": 6377
                  },
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "A",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 6379,
                        "end": 6380
                      },
                      "typeArguments": null,
                      "start": 6379,
                      "end": 6380
                    },
                    "start": 6377,
                    "end": 6380
                  },
                  "value": null,
                  "start": 6370,
                  "end": 6380
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSStringKeyword",
                  "start": 6385,
                  "end": 6391
                },
                "start": 6382,
                "end": 6391
              },
              "start": 6369,
              "end": 6391
            }
          ],
          "start": 6368,
          "end": 6392
        },
        "start": 6358,
        "end": 6392
      },
      "declare": false,
      "start": 6329,
      "end": 6393
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromConditional",
        "optional": false,
        "typeAnnotation": null,
        "start": 6545,
        "end": 6565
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
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 6566,
              "end": 6567
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6566,
            "end": 6567
          }
        ],
        "start": 6565,
        "end": 6568
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6576,
                  "end": 6577
                },
                "typeArguments": null,
                "start": 6576,
                "end": 6577
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 6586,
                "end": 6593
              },
              "trueType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6596,
                  "end": 6597
                },
                "typeArguments": null,
                "start": 6596,
                "end": 6597
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 6600,
                "end": 6605
              },
              "start": 6576,
              "end": 6605
            },
            "start": 6574,
            "end": 6605
          },
          "start": 6569,
          "end": 6605
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 6608,
            "end": 6609
          },
          "typeArguments": null,
          "start": 6608,
          "end": 6609
        },
        "start": 6606,
        "end": 6609
      },
      "body": null,
      "expression": false,
      "start": 6528,
      "end": 6610
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f100",
        "optional": false,
        "typeAnnotation": null,
        "start": 6621,
        "end": 6625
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 6626,
              "end": 6627
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6626,
            "end": 6627
          }
        ],
        "start": 6625,
        "end": 6628
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6636,
                  "end": 6637
                },
                "typeArguments": null,
                "start": 6636,
                "end": 6637
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 6646,
                "end": 6653
              },
              "trueType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6656,
                  "end": 6657
                },
                "typeArguments": null,
                "start": 6656,
                "end": 6657
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 6660,
                "end": 6665
              },
              "start": 6636,
              "end": 6665
            },
            "start": 6634,
            "end": 6665
          },
          "start": 6629,
          "end": 6665
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 6677,
                "end": 6678
              },
              "typeArguments": null,
              "start": 6677,
              "end": 6678
            },
            "start": 6675,
            "end": 6678
          },
          "start": 6667,
          "end": 6678
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6692,
                  "end": 6700
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromConditional",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 6703,
                    "end": 6723
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 6724,
                      "end": 6729
                    }
                  ],
                  "optional": false,
                  "start": 6703,
                  "end": 6730
                },
                "definite": false,
                "start": 6692,
                "end": 6730
              }
            ],
            "declare": false,
            "start": 6686,
            "end": 6731
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 6757,
                        "end": 6765
                      },
                      "typeArguments": null,
                      "start": 6750,
                      "end": 6765
                    },
                    "start": 6748,
                    "end": 6765
                  },
                  "start": 6742,
                  "end": 6765
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6768,
                  "end": 6776
                },
                "definite": false,
                "start": 6742,
                "end": 6776
              }
            ],
            "declare": false,
            "start": 6736,
            "end": 6777
          }
        ],
        "start": 6680,
        "end": 6779
      },
      "expression": false,
      "start": 6612,
      "end": 6779
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Boxed",
        "optional": false,
        "typeAnnotation": null,
        "start": 6786,
        "end": 6791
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
              "start": 6792,
              "end": 6793
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6792,
            "end": 6793
          }
        ],
        "start": 6791,
        "end": 6794
      },
      "typeAnnotation": {
        "type": "TSTypeLiteral",
        "members": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "value",
              "optional": false,
              "typeAnnotation": null,
              "start": 6799,
              "end": 6804
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6806,
                  "end": 6807
                },
                "typeArguments": null,
                "start": 6806,
                "end": 6807
              },
              "start": 6804,
              "end": 6807
            },
            "accessibility": null,
            "static": false,
            "start": 6799,
            "end": 6807
          }
        ],
        "start": 6797,
        "end": 6809
      },
      "declare": false,
      "start": 6781,
      "end": 6810
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromNestedConditional",
        "optional": false,
        "typeAnnotation": null,
        "start": 6828,
        "end": 6854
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 6855,
              "end": 6856
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6855,
            "end": 6856
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 6858,
              "end": 6859
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6858,
            "end": 6859
          }
        ],
        "start": 6854,
        "end": 6860
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6868,
                  "end": 6869
                },
                "typeArguments": null,
                "start": 6868,
                "end": 6869
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 6878,
                "end": 6885
              },
              "trueType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Boxed",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6888,
                  "end": 6893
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
                        "start": 6894,
                        "end": 6895
                      },
                      "typeArguments": null,
                      "start": 6894,
                      "end": 6895
                    }
                  ],
                  "start": 6893,
                  "end": 6896
                },
                "start": 6888,
                "end": 6896
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 6899,
                "end": 6904
              },
              "start": 6868,
              "end": 6904
            },
            "start": 6866,
            "end": 6904
          },
          "start": 6861,
          "end": 6904
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 6907,
            "end": 6908
          },
          "typeArguments": null,
          "start": 6907,
          "end": 6908
        },
        "start": 6905,
        "end": 6908
      },
      "body": null,
      "expression": false,
      "start": 6811,
      "end": 6909
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f101",
        "optional": false,
        "typeAnnotation": null,
        "start": 6920,
        "end": 6924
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 6925,
              "end": 6926
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 6925,
            "end": 6926
          }
        ],
        "start": 6924,
        "end": 6927
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6935,
                  "end": 6936
                },
                "typeArguments": null,
                "start": 6935,
                "end": 6936
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 6945,
                "end": 6952
              },
              "trueType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Boxed",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6955,
                  "end": 6960
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "U",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 6961,
                        "end": 6962
                      },
                      "typeArguments": null,
                      "start": 6961,
                      "end": 6962
                    }
                  ],
                  "start": 6960,
                  "end": 6963
                },
                "start": 6955,
                "end": 6963
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 6966,
                "end": 6971
              },
              "start": 6935,
              "end": 6971
            },
            "start": 6933,
            "end": 6971
          },
          "start": 6928,
          "end": 6971
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 6983,
                "end": 6984
              },
              "typeArguments": null,
              "start": 6983,
              "end": 6984
            },
            "start": 6981,
            "end": 6984
          },
          "start": 6973,
          "end": 6984
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 6998,
                  "end": 7006
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromNestedConditional",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 7009,
                    "end": 7035
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 7036,
                      "end": 7041
                    }
                  ],
                  "optional": false,
                  "start": 7009,
                  "end": 7042
                },
                "definite": false,
                "start": 6998,
                "end": 7042
              }
            ],
            "declare": false,
            "start": 6992,
            "end": 7043
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 7069,
                        "end": 7077
                      },
                      "typeArguments": null,
                      "start": 7062,
                      "end": 7077
                    },
                    "start": 7060,
                    "end": 7077
                  },
                  "start": 7054,
                  "end": 7077
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7080,
                  "end": 7088
                },
                "definite": false,
                "start": 7054,
                "end": 7088
              }
            ],
            "declare": false,
            "start": 7048,
            "end": 7089
          }
        ],
        "start": 6986,
        "end": 7091
      },
      "expression": false,
      "start": 6911,
      "end": 7091
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromInlineObject",
        "optional": false,
        "typeAnnotation": null,
        "start": 7110,
        "end": 7131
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 7132,
              "end": 7133
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7132,
            "end": 7133
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 7135,
              "end": 7136
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7135,
            "end": 7136
          }
        ],
        "start": 7131,
        "end": 7137
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7145,
                  "end": 7146
                },
                "typeArguments": null,
                "start": 7145,
                "end": 7146
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 7155,
                "end": 7162
              },
              "trueType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 7167,
                      "end": 7172
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "T",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 7174,
                          "end": 7175
                        },
                        "typeArguments": null,
                        "start": 7174,
                        "end": 7175
                      },
                      "start": 7172,
                      "end": 7175
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 7167,
                    "end": 7175
                  }
                ],
                "start": 7165,
                "end": 7177
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 7180,
                "end": 7185
              },
              "start": 7145,
              "end": 7185
            },
            "start": 7143,
            "end": 7185
          },
          "start": 7138,
          "end": 7185
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 7188,
            "end": 7189
          },
          "typeArguments": null,
          "start": 7188,
          "end": 7189
        },
        "start": 7186,
        "end": 7189
      },
      "body": null,
      "expression": false,
      "start": 7093,
      "end": 7190
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f102",
        "optional": false,
        "typeAnnotation": null,
        "start": 7200,
        "end": 7204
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 7205,
              "end": 7206
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7205,
            "end": 7206
          }
        ],
        "start": 7204,
        "end": 7207
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7215,
                  "end": 7216
                },
                "typeArguments": null,
                "start": 7215,
                "end": 7216
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 7225,
                "end": 7232
              },
              "trueType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 7237,
                      "end": 7242
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "U",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 7244,
                          "end": 7245
                        },
                        "typeArguments": null,
                        "start": 7244,
                        "end": 7245
                      },
                      "start": 7242,
                      "end": 7245
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 7237,
                    "end": 7245
                  }
                ],
                "start": 7235,
                "end": 7247
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 7250,
                "end": 7255
              },
              "start": 7215,
              "end": 7255
            },
            "start": 7213,
            "end": 7255
          },
          "start": 7208,
          "end": 7255
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 7267,
                "end": 7268
              },
              "typeArguments": null,
              "start": 7267,
              "end": 7268
            },
            "start": 7265,
            "end": 7268
          },
          "start": 7257,
          "end": 7268
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7282,
                  "end": 7290
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromInlineObject",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 7293,
                    "end": 7314
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 7315,
                      "end": 7320
                    }
                  ],
                  "optional": false,
                  "start": 7293,
                  "end": 7321
                },
                "definite": false,
                "start": 7282,
                "end": 7321
              }
            ],
            "declare": false,
            "start": 7276,
            "end": 7322
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 7348,
                        "end": 7356
                      },
                      "typeArguments": null,
                      "start": 7341,
                      "end": 7356
                    },
                    "start": 7339,
                    "end": 7356
                  },
                  "start": 7333,
                  "end": 7356
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7359,
                  "end": 7367
                },
                "definite": false,
                "start": 7333,
                "end": 7367
              }
            ],
            "declare": false,
            "start": 7327,
            "end": 7368
          }
        ],
        "start": 7270,
        "end": 7370
      },
      "expression": false,
      "start": 7191,
      "end": 7370
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromInlineFunction",
        "optional": false,
        "typeAnnotation": null,
        "start": 7389,
        "end": 7412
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 7413,
              "end": 7414
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7413,
            "end": 7414
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 7416,
              "end": 7417
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7416,
            "end": 7417
          }
        ],
        "start": 7412,
        "end": 7418
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7426,
                  "end": 7427
                },
                "typeArguments": null,
                "start": 7426,
                "end": 7427
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 7436,
                "end": 7443
              },
              "trueType": {
                "type": "TSFunctionType",
                "typeParameters": null,
                "params": [
                  {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "arg",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "T",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 7452,
                          "end": 7453
                        },
                        "typeArguments": null,
                        "start": 7452,
                        "end": 7453
                      },
                      "start": 7450,
                      "end": 7453
                    },
                    "start": 7447,
                    "end": 7453
                  }
                ],
                "returnType": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "T",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 7458,
                      "end": 7459
                    },
                    "typeArguments": null,
                    "start": 7458,
                    "end": 7459
                  },
                  "start": 7455,
                  "end": 7459
                },
                "start": 7446,
                "end": 7459
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 7462,
                "end": 7467
              },
              "start": 7426,
              "end": 7467
            },
            "start": 7424,
            "end": 7467
          },
          "start": 7419,
          "end": 7467
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 7470,
            "end": 7471
          },
          "typeArguments": null,
          "start": 7470,
          "end": 7471
        },
        "start": 7468,
        "end": 7471
      },
      "body": null,
      "expression": false,
      "start": 7372,
      "end": 7472
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f103",
        "optional": false,
        "typeAnnotation": null,
        "start": 7482,
        "end": 7486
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 7487,
              "end": 7488
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7487,
            "end": 7488
          }
        ],
        "start": 7486,
        "end": 7489
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7497,
                  "end": 7498
                },
                "typeArguments": null,
                "start": 7497,
                "end": 7498
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 7507,
                "end": 7514
              },
              "trueType": {
                "type": "TSFunctionType",
                "typeParameters": null,
                "params": [
                  {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "arg",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "U",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 7523,
                          "end": 7524
                        },
                        "typeArguments": null,
                        "start": 7523,
                        "end": 7524
                      },
                      "start": 7521,
                      "end": 7524
                    },
                    "start": 7518,
                    "end": 7524
                  }
                ],
                "returnType": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 7529,
                      "end": 7530
                    },
                    "typeArguments": null,
                    "start": 7529,
                    "end": 7530
                  },
                  "start": 7526,
                  "end": 7530
                },
                "start": 7517,
                "end": 7530
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 7533,
                "end": 7538
              },
              "start": 7497,
              "end": 7538
            },
            "start": 7495,
            "end": 7538
          },
          "start": 7490,
          "end": 7538
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 7550,
                "end": 7551
              },
              "typeArguments": null,
              "start": 7550,
              "end": 7551
            },
            "start": 7548,
            "end": 7551
          },
          "start": 7540,
          "end": 7551
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7565,
                  "end": 7573
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromInlineFunction",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 7576,
                    "end": 7599
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 7600,
                      "end": 7605
                    }
                  ],
                  "optional": false,
                  "start": 7576,
                  "end": 7606
                },
                "definite": false,
                "start": 7565,
                "end": 7606
              }
            ],
            "declare": false,
            "start": 7559,
            "end": 7607
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 7633,
                        "end": 7641
                      },
                      "typeArguments": null,
                      "start": 7626,
                      "end": 7641
                    },
                    "start": 7624,
                    "end": 7641
                  },
                  "start": 7618,
                  "end": 7641
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7644,
                  "end": 7652
                },
                "definite": false,
                "start": 7618,
                "end": 7652
              }
            ],
            "declare": false,
            "start": 7612,
            "end": 7653
          }
        ],
        "start": 7553,
        "end": 7655
      },
      "expression": false,
      "start": 7473,
      "end": 7655
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromInlineIntersection",
        "optional": false,
        "typeAnnotation": null,
        "start": 7674,
        "end": 7701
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 7702,
              "end": 7703
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7702,
            "end": 7703
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 7705,
              "end": 7706
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7705,
            "end": 7706
          }
        ],
        "start": 7701,
        "end": 7707
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7715,
                  "end": 7716
                },
                "typeArguments": null,
                "start": 7715,
                "end": 7716
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 7725,
                "end": 7732
              },
              "trueType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSTypeLiteral",
                    "members": [
                      {
                        "type": "TSPropertySignature",
                        "computed": false,
                        "optional": false,
                        "readonly": false,
                        "key": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "a",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 7737,
                          "end": 7738
                        },
                        "typeAnnotation": {
                          "type": "TSTypeAnnotation",
                          "typeAnnotation": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 7740,
                              "end": 7741
                            },
                            "typeArguments": null,
                            "start": 7740,
                            "end": 7741
                          },
                          "start": 7738,
                          "end": 7741
                        },
                        "accessibility": null,
                        "static": false,
                        "start": 7737,
                        "end": 7741
                      }
                    ],
                    "start": 7735,
                    "end": 7743
                  },
                  {
                    "type": "TSTypeLiteral",
                    "members": [
                      {
                        "type": "TSPropertySignature",
                        "computed": false,
                        "optional": false,
                        "readonly": false,
                        "key": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "b",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 7748,
                          "end": 7749
                        },
                        "typeAnnotation": {
                          "type": "TSTypeAnnotation",
                          "typeAnnotation": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 7751,
                              "end": 7752
                            },
                            "typeArguments": null,
                            "start": 7751,
                            "end": 7752
                          },
                          "start": 7749,
                          "end": 7752
                        },
                        "accessibility": null,
                        "static": false,
                        "start": 7748,
                        "end": 7752
                      }
                    ],
                    "start": 7746,
                    "end": 7754
                  }
                ],
                "start": 7735,
                "end": 7754
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 7757,
                "end": 7762
              },
              "start": 7715,
              "end": 7762
            },
            "start": 7713,
            "end": 7762
          },
          "start": 7708,
          "end": 7762
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 7765,
            "end": 7766
          },
          "typeArguments": null,
          "start": 7765,
          "end": 7766
        },
        "start": 7763,
        "end": 7766
      },
      "body": null,
      "expression": false,
      "start": 7657,
      "end": 7767
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f104",
        "optional": false,
        "typeAnnotation": null,
        "start": 7777,
        "end": 7781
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 7782,
              "end": 7783
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 7782,
            "end": 7783
          }
        ],
        "start": 7781,
        "end": 7784
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7792,
                  "end": 7793
                },
                "typeArguments": null,
                "start": 7792,
                "end": 7793
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 7802,
                "end": 7809
              },
              "trueType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSTypeLiteral",
                    "members": [
                      {
                        "type": "TSPropertySignature",
                        "computed": false,
                        "optional": false,
                        "readonly": false,
                        "key": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "a",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 7814,
                          "end": 7815
                        },
                        "typeAnnotation": {
                          "type": "TSTypeAnnotation",
                          "typeAnnotation": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "U",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 7817,
                              "end": 7818
                            },
                            "typeArguments": null,
                            "start": 7817,
                            "end": 7818
                          },
                          "start": 7815,
                          "end": 7818
                        },
                        "accessibility": null,
                        "static": false,
                        "start": 7814,
                        "end": 7818
                      }
                    ],
                    "start": 7812,
                    "end": 7820
                  },
                  {
                    "type": "TSTypeLiteral",
                    "members": [
                      {
                        "type": "TSPropertySignature",
                        "computed": false,
                        "optional": false,
                        "readonly": false,
                        "key": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "b",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 7825,
                          "end": 7826
                        },
                        "typeAnnotation": {
                          "type": "TSTypeAnnotation",
                          "typeAnnotation": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "U",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 7828,
                              "end": 7829
                            },
                            "typeArguments": null,
                            "start": 7828,
                            "end": 7829
                          },
                          "start": 7826,
                          "end": 7829
                        },
                        "accessibility": null,
                        "static": false,
                        "start": 7825,
                        "end": 7829
                      }
                    ],
                    "start": 7823,
                    "end": 7831
                  }
                ],
                "start": 7812,
                "end": 7831
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 7834,
                "end": 7839
              },
              "start": 7792,
              "end": 7839
            },
            "start": 7790,
            "end": 7839
          },
          "start": 7785,
          "end": 7839
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 7851,
                "end": 7852
              },
              "typeArguments": null,
              "start": 7851,
              "end": 7852
            },
            "start": 7849,
            "end": 7852
          },
          "start": 7841,
          "end": 7852
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7866,
                  "end": 7874
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromInlineIntersection",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 7877,
                    "end": 7904
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 7905,
                      "end": 7910
                    }
                  ],
                  "optional": false,
                  "start": 7877,
                  "end": 7911
                },
                "definite": false,
                "start": 7866,
                "end": 7911
              }
            ],
            "declare": false,
            "start": 7860,
            "end": 7912
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 7938,
                        "end": 7946
                      },
                      "typeArguments": null,
                      "start": 7931,
                      "end": 7946
                    },
                    "start": 7929,
                    "end": 7946
                  },
                  "start": 7923,
                  "end": 7946
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 7949,
                  "end": 7957
                },
                "definite": false,
                "start": 7923,
                "end": 7957
              }
            ],
            "declare": false,
            "start": 7917,
            "end": 7958
          }
        ],
        "start": 7854,
        "end": 7960
      },
      "expression": false,
      "start": 7768,
      "end": 7960
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromInlineMapped",
        "optional": false,
        "typeAnnotation": null,
        "start": 7979,
        "end": 8000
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 8001,
              "end": 8002
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8001,
            "end": 8002
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 8004,
              "end": 8005
            },
            "constraint": {
              "type": "TSObjectKeyword",
              "start": 8014,
              "end": 8020
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8004,
            "end": 8020
          }
        ],
        "start": 8000,
        "end": 8021
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8029,
                  "end": 8030
                },
                "typeArguments": null,
                "start": 8029,
                "end": 8030
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 8039,
                "end": 8046
              },
              "trueType": {
                "type": "TSMappedType",
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "K",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8052,
                  "end": 8053
                },
                "constraint": {
                  "type": "TSTypeOperator",
                  "operator": "keyof",
                  "typeAnnotation": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "T",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8063,
                      "end": 8064
                    },
                    "typeArguments": null,
                    "start": 8063,
                    "end": 8064
                  },
                  "start": 8057,
                  "end": 8064
                },
                "nameType": null,
                "typeAnnotation": {
                  "type": "TSIndexedAccessType",
                  "objectType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "T",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8067,
                      "end": 8068
                    },
                    "typeArguments": null,
                    "start": 8067,
                    "end": 8068
                  },
                  "indexType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "K",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8069,
                      "end": 8070
                    },
                    "typeArguments": null,
                    "start": 8069,
                    "end": 8070
                  },
                  "start": 8067,
                  "end": 8071
                },
                "optional": false,
                "readonly": null,
                "start": 8049,
                "end": 8073
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 8076,
                "end": 8081
              },
              "start": 8029,
              "end": 8081
            },
            "start": 8027,
            "end": 8081
          },
          "start": 8022,
          "end": 8081
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 8084,
            "end": 8085
          },
          "typeArguments": null,
          "start": 8084,
          "end": 8085
        },
        "start": 8082,
        "end": 8085
      },
      "body": null,
      "expression": false,
      "start": 7962,
      "end": 8086
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f105",
        "optional": false,
        "typeAnnotation": null,
        "start": 8096,
        "end": 8100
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 8101,
              "end": 8102
            },
            "constraint": {
              "type": "TSObjectKeyword",
              "start": 8111,
              "end": 8117
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8101,
            "end": 8117
          }
        ],
        "start": 8100,
        "end": 8118
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8126,
                  "end": 8127
                },
                "typeArguments": null,
                "start": 8126,
                "end": 8127
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 8136,
                "end": 8143
              },
              "trueType": {
                "type": "TSMappedType",
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "K",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8149,
                  "end": 8150
                },
                "constraint": {
                  "type": "TSTypeOperator",
                  "operator": "keyof",
                  "typeAnnotation": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8160,
                      "end": 8161
                    },
                    "typeArguments": null,
                    "start": 8160,
                    "end": 8161
                  },
                  "start": 8154,
                  "end": 8161
                },
                "nameType": null,
                "typeAnnotation": {
                  "type": "TSIndexedAccessType",
                  "objectType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "U",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8164,
                      "end": 8165
                    },
                    "typeArguments": null,
                    "start": 8164,
                    "end": 8165
                  },
                  "indexType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "K",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8166,
                      "end": 8167
                    },
                    "typeArguments": null,
                    "start": 8166,
                    "end": 8167
                  },
                  "start": 8164,
                  "end": 8168
                },
                "optional": false,
                "readonly": null,
                "start": 8146,
                "end": 8170
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 8173,
                "end": 8178
              },
              "start": 8126,
              "end": 8178
            },
            "start": 8124,
            "end": 8178
          },
          "start": 8119,
          "end": 8178
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 8190,
                "end": 8191
              },
              "typeArguments": null,
              "start": 8190,
              "end": 8191
            },
            "start": 8188,
            "end": 8191
          },
          "start": 8180,
          "end": 8191
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8205,
                  "end": 8213
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromInlineMapped",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 8216,
                    "end": 8237
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8238,
                      "end": 8243
                    }
                  ],
                  "optional": false,
                  "start": 8216,
                  "end": 8244
                },
                "definite": false,
                "start": 8205,
                "end": 8244
              }
            ],
            "declare": false,
            "start": 8199,
            "end": 8245
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 8271,
                        "end": 8279
                      },
                      "typeArguments": null,
                      "start": 8264,
                      "end": 8279
                    },
                    "start": 8262,
                    "end": 8279
                  },
                  "start": 8256,
                  "end": 8279
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8282,
                  "end": 8290
                },
                "definite": false,
                "start": 8256,
                "end": 8290
              }
            ],
            "declare": false,
            "start": 8250,
            "end": 8291
          }
        ],
        "start": 8193,
        "end": 8293
      },
      "expression": false,
      "start": 8087,
      "end": 8293
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromNestedNonDistributiveConditional",
        "optional": false,
        "typeAnnotation": null,
        "start": 8312,
        "end": 8353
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 8354,
              "end": 8355
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8354,
            "end": 8355
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 8357,
              "end": 8358
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8357,
            "end": 8358
          }
        ],
        "start": 8353,
        "end": 8359
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8367,
                  "end": 8368
                },
                "typeArguments": null,
                "start": 8367,
                "end": 8368
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 8377,
                "end": 8384
              },
              "trueType": {
                "type": "TSConditionalType",
                "checkType": {
                  "type": "TSTupleType",
                  "elementTypes": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "X",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 8389,
                        "end": 8390
                      },
                      "typeArguments": null,
                      "start": 8389,
                      "end": 8390
                    }
                  ],
                  "start": 8388,
                  "end": 8391
                },
                "extendsType": {
                  "type": "TSTupleType",
                  "elementTypes": [
                    {
                      "type": "TSStringKeyword",
                      "start": 8401,
                      "end": 8407
                    }
                  ],
                  "start": 8400,
                  "end": 8408
                },
                "trueType": {
                  "type": "TSTypeLiteral",
                  "members": [
                    {
                      "type": "TSPropertySignature",
                      "computed": false,
                      "optional": false,
                      "readonly": false,
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "value",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 8413,
                        "end": 8418
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "T",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 8420,
                            "end": 8421
                          },
                          "typeArguments": null,
                          "start": 8420,
                          "end": 8421
                        },
                        "start": 8418,
                        "end": 8421
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 8413,
                      "end": 8421
                    }
                  ],
                  "start": 8411,
                  "end": 8423
                },
                "falseType": {
                  "type": "TSNeverKeyword",
                  "start": 8426,
                  "end": 8431
                },
                "start": 8388,
                "end": 8431
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 8435,
                "end": 8440
              },
              "start": 8367,
              "end": 8440
            },
            "start": 8365,
            "end": 8440
          },
          "start": 8360,
          "end": 8440
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 8443,
            "end": 8444
          },
          "typeArguments": null,
          "start": 8443,
          "end": 8444
        },
        "start": 8441,
        "end": 8444
      },
      "body": null,
      "expression": false,
      "start": 8295,
      "end": 8445
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f106",
        "optional": false,
        "typeAnnotation": null,
        "start": 8455,
        "end": 8459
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 8460,
              "end": 8461
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8460,
            "end": 8461
          }
        ],
        "start": 8459,
        "end": 8462
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8470,
                  "end": 8471
                },
                "typeArguments": null,
                "start": 8470,
                "end": 8471
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 8480,
                "end": 8487
              },
              "trueType": {
                "type": "TSConditionalType",
                "checkType": {
                  "type": "TSTupleType",
                  "elementTypes": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "U",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 8492,
                        "end": 8493
                      },
                      "typeArguments": null,
                      "start": 8492,
                      "end": 8493
                    }
                  ],
                  "start": 8491,
                  "end": 8494
                },
                "extendsType": {
                  "type": "TSTupleType",
                  "elementTypes": [
                    {
                      "type": "TSStringKeyword",
                      "start": 8504,
                      "end": 8510
                    }
                  ],
                  "start": 8503,
                  "end": 8511
                },
                "trueType": {
                  "type": "TSTypeLiteral",
                  "members": [
                    {
                      "type": "TSPropertySignature",
                      "computed": false,
                      "optional": false,
                      "readonly": false,
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "value",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 8516,
                        "end": 8521
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "U",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 8523,
                            "end": 8524
                          },
                          "typeArguments": null,
                          "start": 8523,
                          "end": 8524
                        },
                        "start": 8521,
                        "end": 8524
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 8516,
                      "end": 8524
                    }
                  ],
                  "start": 8514,
                  "end": 8526
                },
                "falseType": {
                  "type": "TSNeverKeyword",
                  "start": 8529,
                  "end": 8534
                },
                "start": 8491,
                "end": 8534
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 8538,
                "end": 8543
              },
              "start": 8470,
              "end": 8543
            },
            "start": 8468,
            "end": 8543
          },
          "start": 8463,
          "end": 8543
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 8555,
                "end": 8556
              },
              "typeArguments": null,
              "start": 8555,
              "end": 8556
            },
            "start": 8553,
            "end": 8556
          },
          "start": 8545,
          "end": 8556
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8570,
                  "end": 8578
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromNestedNonDistributiveConditional",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 8581,
                    "end": 8622
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8623,
                      "end": 8628
                    }
                  ],
                  "optional": false,
                  "start": 8581,
                  "end": 8629
                },
                "definite": false,
                "start": 8570,
                "end": 8629
              }
            ],
            "declare": false,
            "start": 8564,
            "end": 8630
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 8656,
                        "end": 8664
                      },
                      "typeArguments": null,
                      "start": 8649,
                      "end": 8664
                    },
                    "start": 8647,
                    "end": 8664
                  },
                  "start": 8641,
                  "end": 8664
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8667,
                  "end": 8675
                },
                "definite": false,
                "start": 8641,
                "end": 8675
              }
            ],
            "declare": false,
            "start": 8635,
            "end": 8676
          }
        ],
        "start": 8558,
        "end": 8678
      },
      "expression": false,
      "start": 8446,
      "end": 8678
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromNestedDistributiveConditional",
        "optional": false,
        "typeAnnotation": null,
        "start": 8697,
        "end": 8735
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 8736,
              "end": 8737
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8736,
            "end": 8737
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 8739,
              "end": 8740
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8739,
            "end": 8740
          }
        ],
        "start": 8735,
        "end": 8741
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8749,
                  "end": 8750
                },
                "typeArguments": null,
                "start": 8749,
                "end": 8750
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 8759,
                "end": 8766
              },
              "trueType": {
                "type": "TSConditionalType",
                "checkType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "X",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 8770,
                    "end": 8771
                  },
                  "typeArguments": null,
                  "start": 8770,
                  "end": 8771
                },
                "extendsType": {
                  "type": "TSStringKeyword",
                  "start": 8780,
                  "end": 8786
                },
                "trueType": {
                  "type": "TSTypeLiteral",
                  "members": [
                    {
                      "type": "TSPropertySignature",
                      "computed": false,
                      "optional": false,
                      "readonly": false,
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "value",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 8791,
                        "end": 8796
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "T",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 8798,
                            "end": 8799
                          },
                          "typeArguments": null,
                          "start": 8798,
                          "end": 8799
                        },
                        "start": 8796,
                        "end": 8799
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 8791,
                      "end": 8799
                    }
                  ],
                  "start": 8789,
                  "end": 8801
                },
                "falseType": {
                  "type": "TSNeverKeyword",
                  "start": 8804,
                  "end": 8809
                },
                "start": 8770,
                "end": 8809
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 8813,
                "end": 8818
              },
              "start": 8749,
              "end": 8818
            },
            "start": 8747,
            "end": 8818
          },
          "start": 8742,
          "end": 8818
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 8821,
            "end": 8822
          },
          "typeArguments": null,
          "start": 8821,
          "end": 8822
        },
        "start": 8819,
        "end": 8822
      },
      "body": null,
      "expression": false,
      "start": 8680,
      "end": 8823
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f107",
        "optional": false,
        "typeAnnotation": null,
        "start": 8833,
        "end": 8837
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 8838,
              "end": 8839
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 8838,
            "end": 8839
          }
        ],
        "start": 8837,
        "end": 8840
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8848,
                  "end": 8849
                },
                "typeArguments": null,
                "start": 8848,
                "end": 8849
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 8858,
                "end": 8865
              },
              "trueType": {
                "type": "TSConditionalType",
                "checkType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 8869,
                    "end": 8870
                  },
                  "typeArguments": null,
                  "start": 8869,
                  "end": 8870
                },
                "extendsType": {
                  "type": "TSStringKeyword",
                  "start": 8879,
                  "end": 8885
                },
                "trueType": {
                  "type": "TSTypeLiteral",
                  "members": [
                    {
                      "type": "TSPropertySignature",
                      "computed": false,
                      "optional": false,
                      "readonly": false,
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "value",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 8890,
                        "end": 8895
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "U",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 8897,
                            "end": 8898
                          },
                          "typeArguments": null,
                          "start": 8897,
                          "end": 8898
                        },
                        "start": 8895,
                        "end": 8898
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 8890,
                      "end": 8898
                    }
                  ],
                  "start": 8888,
                  "end": 8900
                },
                "falseType": {
                  "type": "TSNeverKeyword",
                  "start": 8903,
                  "end": 8908
                },
                "start": 8869,
                "end": 8908
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 8912,
                "end": 8917
              },
              "start": 8848,
              "end": 8917
            },
            "start": 8846,
            "end": 8917
          },
          "start": 8841,
          "end": 8917
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 8929,
                "end": 8930
              },
              "typeArguments": null,
              "start": 8929,
              "end": 8930
            },
            "start": 8927,
            "end": 8930
          },
          "start": 8919,
          "end": 8930
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 8944,
                  "end": 8952
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromNestedDistributiveConditional",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 8955,
                    "end": 8993
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 8994,
                      "end": 8999
                    }
                  ],
                  "optional": false,
                  "start": 8955,
                  "end": 9000
                },
                "definite": false,
                "start": 8944,
                "end": 9000
              }
            ],
            "declare": false,
            "start": 8938,
            "end": 9001
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 9027,
                        "end": 9035
                      },
                      "typeArguments": null,
                      "start": 9020,
                      "end": 9035
                    },
                    "start": 9018,
                    "end": 9035
                  },
                  "start": 9012,
                  "end": 9035
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9038,
                  "end": 9046
                },
                "definite": false,
                "start": 9012,
                "end": 9046
              }
            ],
            "declare": false,
            "start": 9006,
            "end": 9047
          }
        ],
        "start": 8932,
        "end": 9049
      },
      "expression": false,
      "start": 8824,
      "end": 9049
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromFalseBranch",
        "optional": false,
        "typeAnnotation": null,
        "start": 9068,
        "end": 9088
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 9089,
              "end": 9090
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9089,
            "end": 9090
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 9092,
              "end": 9093
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9092,
            "end": 9093
          }
        ],
        "start": 9088,
        "end": 9094
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9102,
                  "end": 9103
                },
                "typeArguments": null,
                "start": 9102,
                "end": 9103
              },
              "extendsType": {
                "type": "TSStringKeyword",
                "start": 9112,
                "end": 9118
              },
              "trueType": {
                "type": "TSNeverKeyword",
                "start": 9121,
                "end": 9126
              },
              "falseType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 9131,
                      "end": 9136
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "T",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 9138,
                          "end": 9139
                        },
                        "typeArguments": null,
                        "start": 9138,
                        "end": 9139
                      },
                      "start": 9136,
                      "end": 9139
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 9131,
                    "end": 9139
                  }
                ],
                "start": 9129,
                "end": 9141
              },
              "start": 9102,
              "end": 9141
            },
            "start": 9100,
            "end": 9141
          },
          "start": 9095,
          "end": 9141
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 9144,
            "end": 9145
          },
          "typeArguments": null,
          "start": 9144,
          "end": 9145
        },
        "start": 9142,
        "end": 9145
      },
      "body": null,
      "expression": false,
      "start": 9051,
      "end": 9146
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f108",
        "optional": false,
        "typeAnnotation": null,
        "start": 9156,
        "end": 9160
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 9161,
              "end": 9162
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9161,
            "end": 9162
          }
        ],
        "start": 9160,
        "end": 9163
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9171,
                  "end": 9172
                },
                "typeArguments": null,
                "start": 9171,
                "end": 9172
              },
              "extendsType": {
                "type": "TSStringKeyword",
                "start": 9181,
                "end": 9187
              },
              "trueType": {
                "type": "TSNeverKeyword",
                "start": 9190,
                "end": 9195
              },
              "falseType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 9200,
                      "end": 9205
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "U",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 9207,
                          "end": 9208
                        },
                        "typeArguments": null,
                        "start": 9207,
                        "end": 9208
                      },
                      "start": 9205,
                      "end": 9208
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 9200,
                    "end": 9208
                  }
                ],
                "start": 9198,
                "end": 9210
              },
              "start": 9171,
              "end": 9210
            },
            "start": 9169,
            "end": 9210
          },
          "start": 9164,
          "end": 9210
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 9222,
                "end": 9223
              },
              "typeArguments": null,
              "start": 9222,
              "end": 9223
            },
            "start": 9220,
            "end": 9223
          },
          "start": 9212,
          "end": 9223
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9237,
                  "end": 9245
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromFalseBranch",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 9248,
                    "end": 9268
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 9269,
                      "end": 9274
                    }
                  ],
                  "optional": false,
                  "start": 9248,
                  "end": 9275
                },
                "definite": false,
                "start": 9237,
                "end": 9275
              }
            ],
            "declare": false,
            "start": 9231,
            "end": 9276
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 9302,
                        "end": 9310
                      },
                      "typeArguments": null,
                      "start": 9295,
                      "end": 9310
                    },
                    "start": 9293,
                    "end": 9310
                  },
                  "start": 9287,
                  "end": 9310
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9313,
                  "end": 9321
                },
                "definite": false,
                "start": 9287,
                "end": 9321
              }
            ],
            "declare": false,
            "start": 9281,
            "end": 9322
          }
        ],
        "start": 9225,
        "end": 9324
      },
      "expression": false,
      "start": 9147,
      "end": 9324
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromExtendsType",
        "optional": false,
        "typeAnnotation": null,
        "start": 9343,
        "end": 9363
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 9364,
              "end": 9365
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9364,
            "end": 9365
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 9367,
              "end": 9368
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9367,
            "end": 9368
          }
        ],
        "start": 9363,
        "end": 9369
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9377,
                  "end": 9378
                },
                "typeArguments": null,
                "start": 9377,
                "end": 9378
              },
              "extendsType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 9389,
                      "end": 9394
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "T",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 9396,
                          "end": 9397
                        },
                        "typeArguments": null,
                        "start": 9396,
                        "end": 9397
                      },
                      "start": 9394,
                      "end": 9397
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 9389,
                    "end": 9397
                  }
                ],
                "start": 9387,
                "end": 9399
              },
              "trueType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 1,
                  "raw": "1",
                  "start": 9402,
                  "end": 9403
                },
                "start": 9402,
                "end": 9403
              },
              "falseType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 2,
                  "raw": "2",
                  "start": 9406,
                  "end": 9407
                },
                "start": 9406,
                "end": 9407
              },
              "start": 9377,
              "end": 9407
            },
            "start": 9375,
            "end": 9407
          },
          "start": 9370,
          "end": 9407
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 9410,
            "end": 9411
          },
          "typeArguments": null,
          "start": 9410,
          "end": 9411
        },
        "start": 9408,
        "end": 9411
      },
      "body": null,
      "expression": false,
      "start": 9326,
      "end": 9412
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f109",
        "optional": false,
        "typeAnnotation": null,
        "start": 9422,
        "end": 9426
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 9427,
              "end": 9428
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9427,
            "end": 9428
          }
        ],
        "start": 9426,
        "end": 9429
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9437,
                  "end": 9438
                },
                "typeArguments": null,
                "start": 9437,
                "end": 9438
              },
              "extendsType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 9449,
                      "end": 9454
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "U",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 9456,
                          "end": 9457
                        },
                        "typeArguments": null,
                        "start": 9456,
                        "end": 9457
                      },
                      "start": 9454,
                      "end": 9457
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 9449,
                    "end": 9457
                  }
                ],
                "start": 9447,
                "end": 9459
              },
              "trueType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 1,
                  "raw": "1",
                  "start": 9462,
                  "end": 9463
                },
                "start": 9462,
                "end": 9463
              },
              "falseType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 2,
                  "raw": "2",
                  "start": 9466,
                  "end": 9467
                },
                "start": 9466,
                "end": 9467
              },
              "start": 9437,
              "end": 9467
            },
            "start": 9435,
            "end": 9467
          },
          "start": 9430,
          "end": 9467
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 9479,
                "end": 9480
              },
              "typeArguments": null,
              "start": 9479,
              "end": 9480
            },
            "start": 9477,
            "end": 9480
          },
          "start": 9469,
          "end": 9480
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9494,
                  "end": 9502
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromExtendsType",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 9505,
                    "end": 9525
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 9526,
                      "end": 9531
                    }
                  ],
                  "optional": false,
                  "start": 9505,
                  "end": 9532
                },
                "definite": false,
                "start": 9494,
                "end": 9532
              }
            ],
            "declare": false,
            "start": 9488,
            "end": 9533
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 9559,
                        "end": 9567
                      },
                      "typeArguments": null,
                      "start": 9552,
                      "end": 9567
                    },
                    "start": 9550,
                    "end": 9567
                  },
                  "start": 9544,
                  "end": 9567
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9570,
                  "end": 9578
                },
                "definite": false,
                "start": 9544,
                "end": 9578
              }
            ],
            "declare": false,
            "start": 9538,
            "end": 9579
          }
        ],
        "start": 9482,
        "end": 9581
      },
      "expression": false,
      "start": 9413,
      "end": 9581
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromPlainTarget",
        "optional": false,
        "typeAnnotation": null,
        "start": 9600,
        "end": 9620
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
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 9621,
              "end": 9622
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9621,
            "end": 9622
          }
        ],
        "start": 9620,
        "end": 9623
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "value",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 9633,
                    "end": 9638
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "T",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 9640,
                        "end": 9641
                      },
                      "typeArguments": null,
                      "start": 9640,
                      "end": 9641
                    },
                    "start": 9638,
                    "end": 9641
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 9633,
                  "end": 9641
                }
              ],
              "start": 9631,
              "end": 9643
            },
            "start": 9629,
            "end": 9643
          },
          "start": 9624,
          "end": 9643
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 9646,
            "end": 9647
          },
          "typeArguments": null,
          "start": 9646,
          "end": 9647
        },
        "start": 9644,
        "end": 9647
      },
      "body": null,
      "expression": false,
      "start": 9583,
      "end": 9648
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f110",
        "optional": false,
        "typeAnnotation": null,
        "start": 9658,
        "end": 9662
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 9663,
              "end": 9664
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9663,
            "end": 9664
          }
        ],
        "start": 9662,
        "end": 9665
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9673,
                  "end": 9674
                },
                "typeArguments": null,
                "start": 9673,
                "end": 9674
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 9683,
                "end": 9690
              },
              "trueType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 9695,
                      "end": 9700
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "U",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 9702,
                          "end": 9703
                        },
                        "typeArguments": null,
                        "start": 9702,
                        "end": 9703
                      },
                      "start": 9700,
                      "end": 9703
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 9695,
                    "end": 9703
                  }
                ],
                "start": 9693,
                "end": 9705
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 9708,
                "end": 9713
              },
              "start": 9673,
              "end": 9713
            },
            "start": 9671,
            "end": 9713
          },
          "start": 9666,
          "end": 9713
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 9725,
                "end": 9726
              },
              "typeArguments": null,
              "start": 9725,
              "end": 9726
            },
            "start": 9723,
            "end": 9726
          },
          "start": 9715,
          "end": 9726
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9740,
                  "end": 9748
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromPlainTarget",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 9751,
                    "end": 9771
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 9772,
                      "end": 9777
                    }
                  ],
                  "optional": false,
                  "start": 9751,
                  "end": 9778
                },
                "definite": false,
                "start": 9740,
                "end": 9778
              }
            ],
            "declare": false,
            "start": 9734,
            "end": 9779
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 9805,
                        "end": 9813
                      },
                      "typeArguments": null,
                      "start": 9798,
                      "end": 9813
                    },
                    "start": 9796,
                    "end": 9813
                  },
                  "start": 9790,
                  "end": 9813
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 9816,
                  "end": 9824
                },
                "definite": false,
                "start": 9790,
                "end": 9824
              }
            ],
            "declare": false,
            "start": 9784,
            "end": 9825
          }
        ],
        "start": 9728,
        "end": 9827
      },
      "expression": false,
      "start": 9649,
      "end": 9827
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromWrappedConditional",
        "optional": false,
        "typeAnnotation": null,
        "start": 9846,
        "end": 9873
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 9874,
              "end": 9875
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9874,
            "end": 9875
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 9877,
              "end": 9878
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9877,
            "end": 9878
          }
        ],
        "start": 9873,
        "end": 9879
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "wrap",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 9889,
                    "end": 9893
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSConditionalType",
                      "checkType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "X",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 9895,
                          "end": 9896
                        },
                        "typeArguments": null,
                        "start": 9895,
                        "end": 9896
                      },
                      "extendsType": {
                        "type": "TSUnknownKeyword",
                        "start": 9905,
                        "end": 9912
                      },
                      "trueType": {
                        "type": "TSTypeLiteral",
                        "members": [
                          {
                            "type": "TSPropertySignature",
                            "computed": false,
                            "optional": false,
                            "readonly": false,
                            "key": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "value",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 9917,
                              "end": 9922
                            },
                            "typeAnnotation": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "T",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 9924,
                                  "end": 9925
                                },
                                "typeArguments": null,
                                "start": 9924,
                                "end": 9925
                              },
                              "start": 9922,
                              "end": 9925
                            },
                            "accessibility": null,
                            "static": false,
                            "start": 9917,
                            "end": 9925
                          }
                        ],
                        "start": 9915,
                        "end": 9927
                      },
                      "falseType": {
                        "type": "TSNeverKeyword",
                        "start": 9930,
                        "end": 9935
                      },
                      "start": 9895,
                      "end": 9935
                    },
                    "start": 9893,
                    "end": 9935
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 9889,
                  "end": 9935
                }
              ],
              "start": 9887,
              "end": 9937
            },
            "start": 9885,
            "end": 9937
          },
          "start": 9880,
          "end": 9937
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 9940,
            "end": 9941
          },
          "typeArguments": null,
          "start": 9940,
          "end": 9941
        },
        "start": 9938,
        "end": 9941
      },
      "body": null,
      "expression": false,
      "start": 9829,
      "end": 9942
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f111",
        "optional": false,
        "typeAnnotation": null,
        "start": 9952,
        "end": 9956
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 9957,
              "end": 9958
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 9957,
            "end": 9958
          }
        ],
        "start": 9956,
        "end": 9959
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "wrap",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 9969,
                    "end": 9973
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSConditionalType",
                      "checkType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "U",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 9975,
                          "end": 9976
                        },
                        "typeArguments": null,
                        "start": 9975,
                        "end": 9976
                      },
                      "extendsType": {
                        "type": "TSUnknownKeyword",
                        "start": 9985,
                        "end": 9992
                      },
                      "trueType": {
                        "type": "TSTypeLiteral",
                        "members": [
                          {
                            "type": "TSPropertySignature",
                            "computed": false,
                            "optional": false,
                            "readonly": false,
                            "key": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "value",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 9997,
                              "end": 10002
                            },
                            "typeAnnotation": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "U",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 10004,
                                  "end": 10005
                                },
                                "typeArguments": null,
                                "start": 10004,
                                "end": 10005
                              },
                              "start": 10002,
                              "end": 10005
                            },
                            "accessibility": null,
                            "static": false,
                            "start": 9997,
                            "end": 10005
                          }
                        ],
                        "start": 9995,
                        "end": 10007
                      },
                      "falseType": {
                        "type": "TSNeverKeyword",
                        "start": 10010,
                        "end": 10015
                      },
                      "start": 9975,
                      "end": 10015
                    },
                    "start": 9973,
                    "end": 10015
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 9969,
                  "end": 10015
                }
              ],
              "start": 9967,
              "end": 10017
            },
            "start": 9965,
            "end": 10017
          },
          "start": 9960,
          "end": 10017
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 10029,
                "end": 10030
              },
              "typeArguments": null,
              "start": 10029,
              "end": 10030
            },
            "start": 10027,
            "end": 10030
          },
          "start": 10019,
          "end": 10030
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 10044,
                  "end": 10052
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromWrappedConditional",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 10055,
                    "end": 10082
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 10083,
                      "end": 10088
                    }
                  ],
                  "optional": false,
                  "start": 10055,
                  "end": 10089
                },
                "definite": false,
                "start": 10044,
                "end": 10089
              }
            ],
            "declare": false,
            "start": 10038,
            "end": 10090
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 10116,
                        "end": 10124
                      },
                      "typeArguments": null,
                      "start": 10109,
                      "end": 10124
                    },
                    "start": 10107,
                    "end": 10124
                  },
                  "start": 10101,
                  "end": 10124
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 10127,
                  "end": 10135
                },
                "definite": false,
                "start": 10101,
                "end": 10135
              }
            ],
            "declare": false,
            "start": 10095,
            "end": 10136
          }
        ],
        "start": 10032,
        "end": 10138
      },
      "expression": false,
      "start": 9943,
      "end": 10138
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromCallbackParameter",
        "optional": false,
        "typeAnnotation": null,
        "start": 10157,
        "end": 10183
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 10184,
              "end": 10185
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 10184,
            "end": 10185
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 10187,
              "end": 10188
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 10187,
            "end": 10188
          }
        ],
        "start": 10183,
        "end": 10189
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "cb",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "arg",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSConditionalType",
                      "checkType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "X",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 10200,
                          "end": 10201
                        },
                        "typeArguments": null,
                        "start": 10200,
                        "end": 10201
                      },
                      "extendsType": {
                        "type": "TSUnknownKeyword",
                        "start": 10210,
                        "end": 10217
                      },
                      "trueType": {
                        "type": "TSTypeLiteral",
                        "members": [
                          {
                            "type": "TSPropertySignature",
                            "computed": false,
                            "optional": false,
                            "readonly": false,
                            "key": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "value",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 10222,
                              "end": 10227
                            },
                            "typeAnnotation": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "T",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 10229,
                                  "end": 10230
                                },
                                "typeArguments": null,
                                "start": 10229,
                                "end": 10230
                              },
                              "start": 10227,
                              "end": 10230
                            },
                            "accessibility": null,
                            "static": false,
                            "start": 10222,
                            "end": 10230
                          }
                        ],
                        "start": 10220,
                        "end": 10232
                      },
                      "falseType": {
                        "type": "TSNeverKeyword",
                        "start": 10235,
                        "end": 10240
                      },
                      "start": 10200,
                      "end": 10240
                    },
                    "start": 10198,
                    "end": 10240
                  },
                  "start": 10195,
                  "end": 10240
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSVoidKeyword",
                  "start": 10245,
                  "end": 10249
                },
                "start": 10242,
                "end": 10249
              },
              "start": 10194,
              "end": 10249
            },
            "start": 10192,
            "end": 10249
          },
          "start": 10190,
          "end": 10249
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 10252,
            "end": 10253
          },
          "typeArguments": null,
          "start": 10252,
          "end": 10253
        },
        "start": 10250,
        "end": 10253
      },
      "body": null,
      "expression": false,
      "start": 10140,
      "end": 10254
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f112",
        "optional": false,
        "typeAnnotation": null,
        "start": 10264,
        "end": 10268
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 10269,
              "end": 10270
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 10269,
            "end": 10270
          }
        ],
        "start": 10268,
        "end": 10271
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "cb",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSFunctionType",
              "typeParameters": null,
              "params": [
                {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "arg",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSConditionalType",
                      "checkType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "U",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 10282,
                          "end": 10283
                        },
                        "typeArguments": null,
                        "start": 10282,
                        "end": 10283
                      },
                      "extendsType": {
                        "type": "TSUnknownKeyword",
                        "start": 10292,
                        "end": 10299
                      },
                      "trueType": {
                        "type": "TSTypeLiteral",
                        "members": [
                          {
                            "type": "TSPropertySignature",
                            "computed": false,
                            "optional": false,
                            "readonly": false,
                            "key": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "value",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 10304,
                              "end": 10309
                            },
                            "typeAnnotation": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "U",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 10311,
                                  "end": 10312
                                },
                                "typeArguments": null,
                                "start": 10311,
                                "end": 10312
                              },
                              "start": 10309,
                              "end": 10312
                            },
                            "accessibility": null,
                            "static": false,
                            "start": 10304,
                            "end": 10312
                          }
                        ],
                        "start": 10302,
                        "end": 10314
                      },
                      "falseType": {
                        "type": "TSNeverKeyword",
                        "start": 10317,
                        "end": 10322
                      },
                      "start": 10282,
                      "end": 10322
                    },
                    "start": 10280,
                    "end": 10322
                  },
                  "start": 10277,
                  "end": 10322
                }
              ],
              "returnType": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSVoidKeyword",
                  "start": 10327,
                  "end": 10331
                },
                "start": 10324,
                "end": 10331
              },
              "start": 10276,
              "end": 10331
            },
            "start": 10274,
            "end": 10331
          },
          "start": 10272,
          "end": 10331
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 10343,
                "end": 10344
              },
              "typeArguments": null,
              "start": 10343,
              "end": 10344
            },
            "start": 10341,
            "end": 10344
          },
          "start": 10333,
          "end": 10344
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 10358,
                  "end": 10366
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromCallbackParameter",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 10369,
                    "end": 10395
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cb",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 10396,
                      "end": 10398
                    }
                  ],
                  "optional": false,
                  "start": 10369,
                  "end": 10399
                },
                "definite": false,
                "start": 10358,
                "end": 10399
              }
            ],
            "declare": false,
            "start": 10352,
            "end": 10400
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 10426,
                        "end": 10434
                      },
                      "typeArguments": null,
                      "start": 10419,
                      "end": 10434
                    },
                    "start": 10417,
                    "end": 10434
                  },
                  "start": 10411,
                  "end": 10434
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 10437,
                  "end": 10445
                },
                "definite": false,
                "start": 10411,
                "end": 10445
              }
            ],
            "declare": false,
            "start": 10405,
            "end": 10446
          }
        ],
        "start": 10346,
        "end": 10448
      },
      "expression": false,
      "start": 10255,
      "end": 10448
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "inferFromDeeplyNested",
        "optional": false,
        "typeAnnotation": null,
        "start": 10467,
        "end": 10488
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
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 10489,
              "end": 10490
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 10489,
            "end": 10490
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 10492,
              "end": 10493
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 10492,
            "end": 10493
          }
        ],
        "start": 10488,
        "end": 10494
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "X",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 10502,
                  "end": 10503
                },
                "typeArguments": null,
                "start": 10502,
                "end": 10503
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 10512,
                "end": 10519
              },
              "trueType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 10524,
                      "end": 10525
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeLiteral",
                        "members": [
                          {
                            "type": "TSPropertySignature",
                            "computed": false,
                            "optional": false,
                            "readonly": false,
                            "key": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "b",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 10529,
                              "end": 10530
                            },
                            "typeAnnotation": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSTupleType",
                                "elementTypes": [
                                  {
                                    "type": "TSFunctionType",
                                    "typeParameters": null,
                                    "params": [],
                                    "returnType": {
                                      "type": "TSTypeAnnotation",
                                      "typeAnnotation": {
                                        "type": "TSTypeReference",
                                        "typeName": {
                                          "type": "Identifier",
                                          "decorators": [],
                                          "name": "T",
                                          "optional": false,
                                          "typeAnnotation": null,
                                          "start": 10539,
                                          "end": 10540
                                        },
                                        "typeArguments": null,
                                        "start": 10539,
                                        "end": 10540
                                      },
                                      "start": 10536,
                                      "end": 10540
                                    },
                                    "start": 10533,
                                    "end": 10540
                                  }
                                ],
                                "start": 10532,
                                "end": 10541
                              },
                              "start": 10530,
                              "end": 10541
                            },
                            "accessibility": null,
                            "static": false,
                            "start": 10529,
                            "end": 10541
                          }
                        ],
                        "start": 10527,
                        "end": 10543
                      },
                      "start": 10525,
                      "end": 10543
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 10524,
                    "end": 10543
                  }
                ],
                "start": 10522,
                "end": 10545
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 10548,
                "end": 10553
              },
              "start": 10502,
              "end": 10553
            },
            "start": 10500,
            "end": 10553
          },
          "start": 10495,
          "end": 10553
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 10556,
            "end": 10557
          },
          "typeArguments": null,
          "start": 10556,
          "end": 10557
        },
        "start": 10554,
        "end": 10557
      },
      "body": null,
      "expression": false,
      "start": 10450,
      "end": 10558
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f113",
        "optional": false,
        "typeAnnotation": null,
        "start": 10568,
        "end": 10572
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
              "name": "U",
              "optional": false,
              "typeAnnotation": null,
              "start": 10573,
              "end": 10574
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 10573,
            "end": 10574
          }
        ],
        "start": 10572,
        "end": 10575
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "value",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 10583,
                  "end": 10584
                },
                "typeArguments": null,
                "start": 10583,
                "end": 10584
              },
              "extendsType": {
                "type": "TSUnknownKeyword",
                "start": 10593,
                "end": 10600
              },
              "trueType": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 10605,
                      "end": 10606
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeLiteral",
                        "members": [
                          {
                            "type": "TSPropertySignature",
                            "computed": false,
                            "optional": false,
                            "readonly": false,
                            "key": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "b",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 10610,
                              "end": 10611
                            },
                            "typeAnnotation": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSTupleType",
                                "elementTypes": [
                                  {
                                    "type": "TSFunctionType",
                                    "typeParameters": null,
                                    "params": [],
                                    "returnType": {
                                      "type": "TSTypeAnnotation",
                                      "typeAnnotation": {
                                        "type": "TSTypeReference",
                                        "typeName": {
                                          "type": "Identifier",
                                          "decorators": [],
                                          "name": "U",
                                          "optional": false,
                                          "typeAnnotation": null,
                                          "start": 10620,
                                          "end": 10621
                                        },
                                        "typeArguments": null,
                                        "start": 10620,
                                        "end": 10621
                                      },
                                      "start": 10617,
                                      "end": 10621
                                    },
                                    "start": 10614,
                                    "end": 10621
                                  }
                                ],
                                "start": 10613,
                                "end": 10622
                              },
                              "start": 10611,
                              "end": 10622
                            },
                            "accessibility": null,
                            "static": false,
                            "start": 10610,
                            "end": 10622
                          }
                        ],
                        "start": 10608,
                        "end": 10624
                      },
                      "start": 10606,
                      "end": 10624
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 10605,
                    "end": 10624
                  }
                ],
                "start": 10603,
                "end": 10626
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 10629,
                "end": 10634
              },
              "start": 10583,
              "end": 10634
            },
            "start": 10581,
            "end": 10634
          },
          "start": 10576,
          "end": 10634
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "ordinary",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U",
                "optional": false,
                "typeAnnotation": null,
                "start": 10646,
                "end": 10647
              },
              "typeArguments": null,
              "start": 10646,
              "end": 10647
            },
            "start": 10644,
            "end": 10647
          },
          "start": 10636,
          "end": 10647
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "inferred",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 10661,
                  "end": 10669
                },
                "init": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "inferFromDeeplyNested",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 10672,
                    "end": 10693
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 10694,
                      "end": 10699
                    }
                  ],
                  "optional": false,
                  "start": 10672,
                  "end": 10700
                },
                "definite": false,
                "start": 10661,
                "end": 10700
              }
            ],
            "declare": false,
            "start": 10655,
            "end": 10701
          },
          {
            "type": "VariableDeclaration",
            "kind": "const",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "accept",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "inferred",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 10727,
                        "end": 10735
                      },
                      "typeArguments": null,
                      "start": 10720,
                      "end": 10735
                    },
                    "start": 10718,
                    "end": 10735
                  },
                  "start": 10712,
                  "end": 10735
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ordinary",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 10738,
                  "end": 10746
                },
                "definite": false,
                "start": 10712,
                "end": 10746
              }
            ],
            "declare": false,
            "start": 10706,
            "end": 10747
          }
        ],
        "start": 10649,
        "end": 10749
      },
      "expression": false,
      "start": 10559,
      "end": 10749
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 10749
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "type",
    "start": 0,
    "end": 4
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 5,
    "end": 13
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 13,
    "end": 14
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 14,
    "end": 15
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 15,
    "end": 16
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 17,
    "end": 18
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 23,
    "end": 24
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 25,
    "end": 32
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 33,
    "end": 34
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 34,
    "end": 39
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 40,
    "end": 41
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 41,
    "end": 42
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 42,
    "end": 43
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 43,
    "end": 44
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 45,
    "end": 46
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 47,
    "end": 48
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 49,
    "end": 50
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 55,
    "end": 56
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 57,
    "end": 64
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 65,
    "end": 66
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 66,
    "end": 69
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 69,
    "end": 73
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 73,
    "end": 74
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 75,
    "end": 78
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 78,
    "end": 79
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 79,
    "end": 80
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 80,
    "end": 81
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 82,
    "end": 84
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 85,
    "end": 90
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 91,
    "end": 92
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 93,
    "end": 94
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 95,
    "end": 96
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 97,
    "end": 98
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 103,
    "end": 104
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 105,
    "end": 112
  },
  {
    "type": "Identifier",
    "value": "Promise",
    "start": 113,
    "end": 120
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 120,
    "end": 121
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 121,
    "end": 126
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 127,
    "end": 128
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 128,
    "end": 129
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 130,
    "end": 131
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 132,
    "end": 133
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 134,
    "end": 135
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 140,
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
    "start": 144,
    "end": 148
  },
  {
    "type": "Identifier",
    "value": "T00",
    "start": 149,
    "end": 152
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 153,
    "end": 154
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 155,
    "end": 163
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 163,
    "end": 164
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 164,
    "end": 170
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 170,
    "end": 171
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 171,
    "end": 172
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 184,
    "end": 188
  },
  {
    "type": "Identifier",
    "value": "T01",
    "start": 189,
    "end": 192
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 193,
    "end": 194
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 195,
    "end": 203
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 203,
    "end": 204
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 204,
    "end": 210
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 210,
    "end": 211
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 211,
    "end": 212
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 212,
    "end": 213
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 213,
    "end": 214
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 226,
    "end": 230
  },
  {
    "type": "Identifier",
    "value": "T02",
    "start": 231,
    "end": 234
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 235,
    "end": 236
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 237,
    "end": 245
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 245,
    "end": 246
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 246,
    "end": 247
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 247,
    "end": 248
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 249,
    "end": 251
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 252,
    "end": 258
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 258,
    "end": 259
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 259,
    "end": 260
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 272,
    "end": 276
  },
  {
    "type": "Identifier",
    "value": "T03",
    "start": 277,
    "end": 280
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 281,
    "end": 282
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 283,
    "end": 291
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 291,
    "end": 292
  },
  {
    "type": "Identifier",
    "value": "Promise",
    "start": 292,
    "end": 299
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 299,
    "end": 300
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 300,
    "end": 306
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 306,
    "end": 307
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 307,
    "end": 308
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 308,
    "end": 309
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 321,
    "end": 325
  },
  {
    "type": "Identifier",
    "value": "T04",
    "start": 326,
    "end": 329
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 330,
    "end": 331
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 332,
    "end": 340
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 340,
    "end": 341
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 341,
    "end": 349
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 349,
    "end": 350
  },
  {
    "type": "Identifier",
    "value": "Promise",
    "start": 350,
    "end": 357
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 357,
    "end": 358
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 358,
    "end": 364
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 364,
    "end": 365
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 365,
    "end": 366
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 366,
    "end": 367
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 367,
    "end": 368
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 368,
    "end": 369
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 369,
    "end": 370
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 382,
    "end": 386
  },
  {
    "type": "Identifier",
    "value": "T05",
    "start": 387,
    "end": 390
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 391,
    "end": 392
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 393,
    "end": 401
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 401,
    "end": 402
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 402,
    "end": 405
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 405,
    "end": 406
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 406,
    "end": 407
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 416,
    "end": 420
  },
  {
    "type": "Identifier",
    "value": "T06",
    "start": 421,
    "end": 424
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 425,
    "end": 426
  },
  {
    "type": "Identifier",
    "value": "Unpacked",
    "start": 427,
    "end": 435
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 435,
    "end": 436
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 436,
    "end": 441
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 441,
    "end": 442
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 442,
    "end": 443
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 455,
    "end": 463
  },
  {
    "type": "Identifier",
    "value": "f1",
    "start": 464,
    "end": 466
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 466,
    "end": 467
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 467,
    "end": 468
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 468,
    "end": 469
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 470,
    "end": 476
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 476,
    "end": 477
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 478,
    "end": 479
  },
  {
    "type": "Keyword",
    "value": "return",
    "start": 484,
    "end": 490
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 491,
    "end": 492
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 493,
    "end": 494
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 494,
    "end": 495
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 496,
    "end": 497
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 497,
    "end": 498
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 499,
    "end": 500
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 500,
    "end": 501
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 502,
    "end": 503
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 504,
    "end": 505
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 505,
    "end": 506
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 507,
    "end": 508
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 510,
    "end": 515
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 516,
    "end": 517
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 518,
    "end": 519
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 524,
    "end": 525
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 526,
    "end": 527
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 528,
    "end": 529
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 529,
    "end": 530
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 535,
    "end": 536
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 537,
    "end": 538
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 539,
    "end": 540
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 540,
    "end": 541
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 542,
    "end": 543
  },
  {
    "type": "Identifier",
    "value": "abstract",
    "start": 545,
    "end": 553
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 554,
    "end": 559
  },
  {
    "type": "Identifier",
    "value": "Abstract",
    "start": 560,
    "end": 568
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 569,
    "end": 570
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 575,
    "end": 576
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 577,
    "end": 578
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 579,
    "end": 580
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 580,
    "end": 581
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 586,
    "end": 587
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 588,
    "end": 589
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 590,
    "end": 591
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 591,
    "end": 592
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 593,
    "end": 594
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 596,
    "end": 600
  },
  {
    "type": "Identifier",
    "value": "T10",
    "start": 601,
    "end": 604
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 605,
    "end": 606
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 607,
    "end": 617
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 617,
    "end": 618
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 618,
    "end": 619
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 619,
    "end": 620
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 621,
    "end": 623
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 624,
    "end": 630
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 630,
    "end": 631
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 631,
    "end": 632
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 644,
    "end": 648
  },
  {
    "type": "Identifier",
    "value": "T11",
    "start": 649,
    "end": 652
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 653,
    "end": 654
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 655,
    "end": 665
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 665,
    "end": 666
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 666,
    "end": 667
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 667,
    "end": 668
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 668,
    "end": 669
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 670,
    "end": 676
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 676,
    "end": 677
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 678,
    "end": 680
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 681,
    "end": 685
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 685,
    "end": 686
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 686,
    "end": 687
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 697,
    "end": 701
  },
  {
    "type": "Identifier",
    "value": "T12",
    "start": 702,
    "end": 705
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 706,
    "end": 707
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 708,
    "end": 718
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 718,
    "end": 719
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 719,
    "end": 720
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 720,
    "end": 721
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 721,
    "end": 722
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 722,
    "end": 723
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 723,
    "end": 724
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 724,
    "end": 725
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 726,
    "end": 728
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 729,
    "end": 730
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 730,
    "end": 731
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 731,
    "end": 732
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 732,
    "end": 733
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 741,
    "end": 745
  },
  {
    "type": "Identifier",
    "value": "T13",
    "start": 746,
    "end": 749
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 750,
    "end": 751
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 752,
    "end": 762
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 762,
    "end": 763
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 763,
    "end": 764
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 764,
    "end": 765
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 765,
    "end": 766
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 767,
    "end": 774
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 775,
    "end": 776
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 776,
    "end": 777
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 778,
    "end": 779
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 780,
    "end": 787
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 788,
    "end": 794
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 794,
    "end": 795
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 795,
    "end": 796
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 796,
    "end": 797
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 797,
    "end": 798
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 798,
    "end": 799
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 800,
    "end": 802
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 803,
    "end": 804
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 804,
    "end": 805
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 805,
    "end": 806
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 806,
    "end": 807
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 821,
    "end": 825
  },
  {
    "type": "Identifier",
    "value": "T14",
    "start": 826,
    "end": 829
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 830,
    "end": 831
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 832,
    "end": 842
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 842,
    "end": 843
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 843,
    "end": 849
  },
  {
    "type": "Identifier",
    "value": "f1",
    "start": 850,
    "end": 852
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 852,
    "end": 853
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 853,
    "end": 854
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 884,
    "end": 888
  },
  {
    "type": "Identifier",
    "value": "T15",
    "start": 889,
    "end": 892
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 893,
    "end": 894
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 895,
    "end": 905
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 905,
    "end": 906
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 906,
    "end": 909
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 909,
    "end": 910
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 910,
    "end": 911
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 920,
    "end": 924
  },
  {
    "type": "Identifier",
    "value": "T16",
    "start": 925,
    "end": 928
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 929,
    "end": 930
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 931,
    "end": 941
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 941,
    "end": 942
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 942,
    "end": 947
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 947,
    "end": 948
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 948,
    "end": 949
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 960,
    "end": 964
  },
  {
    "type": "Identifier",
    "value": "T17",
    "start": 965,
    "end": 968
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 969,
    "end": 970
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 971,
    "end": 981
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 981,
    "end": 982
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 982,
    "end": 988
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 988,
    "end": 989
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 989,
    "end": 990
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1001,
    "end": 1005
  },
  {
    "type": "Identifier",
    "value": "T18",
    "start": 1006,
    "end": 1009
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1010,
    "end": 1011
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 1012,
    "end": 1022
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1022,
    "end": 1023
  },
  {
    "type": "Identifier",
    "value": "Function",
    "start": 1023,
    "end": 1031
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1031,
    "end": 1032
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1032,
    "end": 1033
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1044,
    "end": 1048
  },
  {
    "type": "Identifier",
    "value": "T19",
    "start": 1049,
    "end": 1052
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1052,
    "end": 1053
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1053,
    "end": 1054
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1055,
    "end": 1062
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1063,
    "end": 1066
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1066,
    "end": 1067
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1067,
    "end": 1068
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1068,
    "end": 1069
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1070,
    "end": 1071
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 1072,
    "end": 1082
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1082,
    "end": 1083
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1083,
    "end": 1084
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1084,
    "end": 1085
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1085,
    "end": 1086
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1087,
    "end": 1093
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1093,
    "end": 1094
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 1095,
    "end": 1098
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 1098,
    "end": 1102
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1102,
    "end": 1103
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1104,
    "end": 1105
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1105,
    "end": 1106
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1107,
    "end": 1109
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1110,
    "end": 1111
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1111,
    "end": 1112
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1112,
    "end": 1113
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1113,
    "end": 1114
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1114,
    "end": 1115
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1125,
    "end": 1129
  },
  {
    "type": "Identifier",
    "value": "U10",
    "start": 1130,
    "end": 1133
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1134,
    "end": 1135
  },
  {
    "type": "Identifier",
    "value": "InstanceType",
    "start": 1136,
    "end": 1148
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1148,
    "end": 1149
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 1149,
    "end": 1155
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 1156,
    "end": 1157
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1157,
    "end": 1158
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1158,
    "end": 1159
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1166,
    "end": 1170
  },
  {
    "type": "Identifier",
    "value": "U11",
    "start": 1171,
    "end": 1174
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1175,
    "end": 1176
  },
  {
    "type": "Identifier",
    "value": "InstanceType",
    "start": 1177,
    "end": 1189
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1189,
    "end": 1190
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1190,
    "end": 1193
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1193,
    "end": 1194
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1194,
    "end": 1195
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1204,
    "end": 1208
  },
  {
    "type": "Identifier",
    "value": "U12",
    "start": 1209,
    "end": 1212
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1213,
    "end": 1214
  },
  {
    "type": "Identifier",
    "value": "InstanceType",
    "start": 1215,
    "end": 1227
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1227,
    "end": 1228
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 1228,
    "end": 1233
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1233,
    "end": 1234
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1234,
    "end": 1235
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1246,
    "end": 1250
  },
  {
    "type": "Identifier",
    "value": "U13",
    "start": 1251,
    "end": 1254
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1255,
    "end": 1256
  },
  {
    "type": "Identifier",
    "value": "InstanceType",
    "start": 1257,
    "end": 1269
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1269,
    "end": 1270
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1270,
    "end": 1276
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1276,
    "end": 1277
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1277,
    "end": 1278
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1289,
    "end": 1293
  },
  {
    "type": "Identifier",
    "value": "U14",
    "start": 1294,
    "end": 1297
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1298,
    "end": 1299
  },
  {
    "type": "Identifier",
    "value": "InstanceType",
    "start": 1300,
    "end": 1312
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1312,
    "end": 1313
  },
  {
    "type": "Identifier",
    "value": "Function",
    "start": 1313,
    "end": 1321
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1321,
    "end": 1322
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1322,
    "end": 1323
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1334,
    "end": 1338
  },
  {
    "type": "Identifier",
    "value": "U15",
    "start": 1339,
    "end": 1342
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1343,
    "end": 1344
  },
  {
    "type": "Identifier",
    "value": "InstanceType",
    "start": 1345,
    "end": 1357
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1357,
    "end": 1358
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 1358,
    "end": 1364
  },
  {
    "type": "Identifier",
    "value": "Abstract",
    "start": 1365,
    "end": 1373
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1373,
    "end": 1374
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1374,
    "end": 1375
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1389,
    "end": 1393
  },
  {
    "type": "Identifier",
    "value": "U16",
    "start": 1394,
    "end": 1397
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1397,
    "end": 1398
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1398,
    "end": 1399
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1400,
    "end": 1407
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1408,
    "end": 1411
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1411,
    "end": 1412
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1412,
    "end": 1413
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1413,
    "end": 1414
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1415,
    "end": 1416
  },
  {
    "type": "Identifier",
    "value": "InstanceType",
    "start": 1417,
    "end": 1429
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1429,
    "end": 1430
  },
  {
    "type": "Keyword",
    "value": "new",
    "start": 1430,
    "end": 1433
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1434,
    "end": 1435
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1435,
    "end": 1436
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1436,
    "end": 1437
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1438,
    "end": 1444
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1444,
    "end": 1445
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 1446,
    "end": 1449
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 1449,
    "end": 1453
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1453,
    "end": 1454
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1455,
    "end": 1456
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1456,
    "end": 1457
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1458,
    "end": 1460
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1461,
    "end": 1462
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1462,
    "end": 1463
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1463,
    "end": 1464
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1464,
    "end": 1465
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1465,
    "end": 1466
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1475,
    "end": 1479
  },
  {
    "type": "Identifier",
    "value": "U17",
    "start": 1480,
    "end": 1483
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1483,
    "end": 1484
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1484,
    "end": 1485
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1486,
    "end": 1493
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1494,
    "end": 1497
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1497,
    "end": 1498
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1498,
    "end": 1499
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1499,
    "end": 1500
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1501,
    "end": 1502
  },
  {
    "type": "Identifier",
    "value": "InstanceType",
    "start": 1503,
    "end": 1515
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1515,
    "end": 1516
  },
  {
    "type": "Identifier",
    "value": "abstract",
    "start": 1516,
    "end": 1524
  },
  {
    "type": "Keyword",
    "value": "new",
    "start": 1525,
    "end": 1528
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1529,
    "end": 1530
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1530,
    "end": 1531
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1531,
    "end": 1532
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1533,
    "end": 1539
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1539,
    "end": 1540
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 1541,
    "end": 1544
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 1544,
    "end": 1548
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1548,
    "end": 1549
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1550,
    "end": 1551
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1551,
    "end": 1552
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1553,
    "end": 1555
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1556,
    "end": 1557
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1557,
    "end": 1558
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1558,
    "end": 1559
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1559,
    "end": 1560
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1560,
    "end": 1561
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1571,
    "end": 1575
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 1576,
    "end": 1588
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1588,
    "end": 1589
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1589,
    "end": 1590
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1591,
    "end": 1598
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1599,
    "end": 1600
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1600,
    "end": 1601
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1601,
    "end": 1602
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1603,
    "end": 1606
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1606,
    "end": 1607
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1608,
    "end": 1610
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1611,
    "end": 1614
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1614,
    "end": 1615
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1616,
    "end": 1617
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1618,
    "end": 1619
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1620,
    "end": 1627
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1628,
    "end": 1629
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1629,
    "end": 1630
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1630,
    "end": 1631
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 1632,
    "end": 1637
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1638,
    "end": 1639
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1639,
    "end": 1640
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1641,
    "end": 1643
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1644,
    "end": 1647
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1648,
    "end": 1649
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1650,
    "end": 1651
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1652,
    "end": 1653
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1654,
    "end": 1657
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1657,
    "end": 1658
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1660,
    "end": 1664
  },
  {
    "type": "Identifier",
    "value": "T20",
    "start": 1665,
    "end": 1668
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1669,
    "end": 1670
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 1671,
    "end": 1683
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1683,
    "end": 1684
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1684,
    "end": 1685
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1685,
    "end": 1686
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1687,
    "end": 1689
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 1690,
    "end": 1694
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1694,
    "end": 1695
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1695,
    "end": 1696
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1704,
    "end": 1708
  },
  {
    "type": "Identifier",
    "value": "T21",
    "start": 1709,
    "end": 1712
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1713,
    "end": 1714
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 1715,
    "end": 1727
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1727,
    "end": 1728
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1728,
    "end": 1729
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1729,
    "end": 1730
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1730,
    "end": 1731
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1732,
    "end": 1738
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1738,
    "end": 1739
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1740,
    "end": 1742
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1743,
    "end": 1749
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1749,
    "end": 1750
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1750,
    "end": 1751
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1763,
    "end": 1767
  },
  {
    "type": "Identifier",
    "value": "T22",
    "start": 1768,
    "end": 1771
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1772,
    "end": 1773
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 1774,
    "end": 1786
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1786,
    "end": 1787
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1787,
    "end": 1788
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1788,
    "end": 1789
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1789,
    "end": 1790
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1790,
    "end": 1791
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1792,
    "end": 1798
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1798,
    "end": 1799
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1800,
    "end": 1802
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1803,
    "end": 1809
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1809,
    "end": 1810
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1810,
    "end": 1811
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1835,
    "end": 1839
  },
  {
    "type": "Identifier",
    "value": "T23",
    "start": 1840,
    "end": 1843
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1844,
    "end": 1845
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 1846,
    "end": 1858
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1858,
    "end": 1859
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1859,
    "end": 1860
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 1860,
    "end": 1863
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 1863,
    "end": 1867
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1867,
    "end": 1868
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1869,
    "end": 1875
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1875,
    "end": 1876
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1876,
    "end": 1877
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1877,
    "end": 1878
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1879,
    "end": 1881
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1882,
    "end": 1888
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1888,
    "end": 1889
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1889,
    "end": 1890
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1902,
    "end": 1906
  },
  {
    "type": "Identifier",
    "value": "T24",
    "start": 1907,
    "end": 1910
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1911,
    "end": 1912
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 1913,
    "end": 1925
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1925,
    "end": 1926
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1926,
    "end": 1927
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1927,
    "end": 1928
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1928,
    "end": 1929
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1930,
    "end": 1936
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1936,
    "end": 1937
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 1938,
    "end": 1939
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1939,
    "end": 1940
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1941,
    "end": 1947
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1947,
    "end": 1948
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1949,
    "end": 1951
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1952,
    "end": 1958
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1958,
    "end": 1959
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1959,
    "end": 1960
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1971,
    "end": 1975
  },
  {
    "type": "Identifier",
    "value": "T25",
    "start": 1976,
    "end": 1979
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1980,
    "end": 1981
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 1982,
    "end": 1994
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1994,
    "end": 1995
  },
  {
    "type": "Identifier",
    "value": "Function",
    "start": 1995,
    "end": 2003
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2003,
    "end": 2004
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2004,
    "end": 2005
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2016,
    "end": 2020
  },
  {
    "type": "Identifier",
    "value": "T26",
    "start": 2021,
    "end": 2024
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2025,
    "end": 2026
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 2027,
    "end": 2039
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2039,
    "end": 2040
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 2040,
    "end": 2043
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2043,
    "end": 2044
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2044,
    "end": 2045
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2054,
    "end": 2058
  },
  {
    "type": "Identifier",
    "value": "T27",
    "start": 2059,
    "end": 2062
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2063,
    "end": 2064
  },
  {
    "type": "Identifier",
    "value": "ArgumentType",
    "start": 2065,
    "end": 2077
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2077,
    "end": 2078
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 2078,
    "end": 2083
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2083,
    "end": 2084
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2084,
    "end": 2085
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2097,
    "end": 2101
  },
  {
    "type": "Identifier",
    "value": "X1",
    "start": 2102,
    "end": 2104
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2104,
    "end": 2105
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2105,
    "end": 2106
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2107,
    "end": 2114
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2115,
    "end": 2116
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2117,
    "end": 2118
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2118,
    "end": 2119
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 2120,
    "end": 2123
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2123,
    "end": 2124
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 2125,
    "end": 2126
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2126,
    "end": 2127
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 2128,
    "end": 2131
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2132,
    "end": 2133
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2133,
    "end": 2134
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2135,
    "end": 2136
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2137,
    "end": 2138
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2139,
    "end": 2146
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2147,
    "end": 2148
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2149,
    "end": 2150
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2150,
    "end": 2151
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 2152,
    "end": 2157
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 2158,
    "end": 2159
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2159,
    "end": 2160
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 2161,
    "end": 2162
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2162,
    "end": 2163
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 2164,
    "end": 2169
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 2170,
    "end": 2171
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2172,
    "end": 2173
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 2174,
    "end": 2175
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2176,
    "end": 2177
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 2177,
    "end": 2178
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2178,
    "end": 2179
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 2180,
    "end": 2181
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2181,
    "end": 2182
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2183,
    "end": 2184
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 2185,
    "end": 2188
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2188,
    "end": 2189
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2191,
    "end": 2195
  },
  {
    "type": "Identifier",
    "value": "T30",
    "start": 2196,
    "end": 2199
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2200,
    "end": 2201
  },
  {
    "type": "Identifier",
    "value": "X1",
    "start": 2202,
    "end": 2204
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2204,
    "end": 2205
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2205,
    "end": 2206
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2207,
    "end": 2208
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2208,
    "end": 2209
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 2210,
    "end": 2213
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2213,
    "end": 2214
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 2215,
    "end": 2216
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2216,
    "end": 2217
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 2218,
    "end": 2221
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2222,
    "end": 2223
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2223,
    "end": 2224
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2224,
    "end": 2225
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2241,
    "end": 2245
  },
  {
    "type": "Identifier",
    "value": "T31",
    "start": 2246,
    "end": 2249
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2250,
    "end": 2251
  },
  {
    "type": "Identifier",
    "value": "X1",
    "start": 2252,
    "end": 2254
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2254,
    "end": 2255
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2255,
    "end": 2256
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2257,
    "end": 2258
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2258,
    "end": 2259
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2260,
    "end": 2266
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2266,
    "end": 2267
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 2268,
    "end": 2269
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2269,
    "end": 2270
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2271,
    "end": 2277
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2278,
    "end": 2279
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2279,
    "end": 2280
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2280,
    "end": 2281
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2303,
    "end": 2307
  },
  {
    "type": "Identifier",
    "value": "T32",
    "start": 2308,
    "end": 2311
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2312,
    "end": 2313
  },
  {
    "type": "Identifier",
    "value": "X1",
    "start": 2314,
    "end": 2316
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2316,
    "end": 2317
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2317,
    "end": 2318
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2319,
    "end": 2320
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2320,
    "end": 2321
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2322,
    "end": 2328
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2328,
    "end": 2329
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 2330,
    "end": 2331
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2331,
    "end": 2332
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2333,
    "end": 2339
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2339,
    "end": 2340
  },
  {
    "type": "Identifier",
    "value": "z",
    "start": 2341,
    "end": 2342
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2342,
    "end": 2343
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2344,
    "end": 2351
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2352,
    "end": 2353
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2353,
    "end": 2354
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2354,
    "end": 2355
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2378,
    "end": 2382
  },
  {
    "type": "Identifier",
    "value": "X2",
    "start": 2383,
    "end": 2385
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2385,
    "end": 2386
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2386,
    "end": 2387
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2387,
    "end": 2388
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2389,
    "end": 2390
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2391,
    "end": 2392
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2393,
    "end": 2400
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2401,
    "end": 2402
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2403,
    "end": 2404
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2404,
    "end": 2405
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 2406,
    "end": 2411
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2412,
    "end": 2413
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2413,
    "end": 2414
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2415,
    "end": 2416
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2416,
    "end": 2417
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 2418,
    "end": 2423
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2424,
    "end": 2425
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2426,
    "end": 2427
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 2428,
    "end": 2429
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2430,
    "end": 2431
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2432,
    "end": 2433
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 2434,
    "end": 2439
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2439,
    "end": 2440
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2442,
    "end": 2446
  },
  {
    "type": "Identifier",
    "value": "T40",
    "start": 2447,
    "end": 2450
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2451,
    "end": 2452
  },
  {
    "type": "Identifier",
    "value": "X2",
    "start": 2453,
    "end": 2455
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2455,
    "end": 2456
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2456,
    "end": 2457
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2457,
    "end": 2458
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2458,
    "end": 2459
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2459,
    "end": 2460
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2471,
    "end": 2475
  },
  {
    "type": "Identifier",
    "value": "T41",
    "start": 2476,
    "end": 2479
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2480,
    "end": 2481
  },
  {
    "type": "Identifier",
    "value": "X2",
    "start": 2482,
    "end": 2484
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2484,
    "end": 2485
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2485,
    "end": 2486
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2487,
    "end": 2488
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2488,
    "end": 2489
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2490,
    "end": 2496
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2497,
    "end": 2498
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2498,
    "end": 2499
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2499,
    "end": 2500
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2511,
    "end": 2515
  },
  {
    "type": "Identifier",
    "value": "T42",
    "start": 2516,
    "end": 2519
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2520,
    "end": 2521
  },
  {
    "type": "Identifier",
    "value": "X2",
    "start": 2522,
    "end": 2524
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2524,
    "end": 2525
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2525,
    "end": 2526
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2527,
    "end": 2528
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2528,
    "end": 2529
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2530,
    "end": 2536
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2536,
    "end": 2537
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2538,
    "end": 2539
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2539,
    "end": 2540
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2541,
    "end": 2547
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2548,
    "end": 2549
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2549,
    "end": 2550
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2550,
    "end": 2551
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2563,
    "end": 2567
  },
  {
    "type": "Identifier",
    "value": "T43",
    "start": 2568,
    "end": 2571
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2572,
    "end": 2573
  },
  {
    "type": "Identifier",
    "value": "X2",
    "start": 2574,
    "end": 2576
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2576,
    "end": 2577
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2577,
    "end": 2578
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2579,
    "end": 2580
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2580,
    "end": 2581
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2582,
    "end": 2588
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2588,
    "end": 2589
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2590,
    "end": 2591
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2591,
    "end": 2592
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2593,
    "end": 2599
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2600,
    "end": 2601
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2601,
    "end": 2602
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2602,
    "end": 2603
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2624,
    "end": 2628
  },
  {
    "type": "Identifier",
    "value": "T44",
    "start": 2629,
    "end": 2632
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2633,
    "end": 2634
  },
  {
    "type": "Identifier",
    "value": "X2",
    "start": 2635,
    "end": 2637
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2637,
    "end": 2638
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2638,
    "end": 2639
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2640,
    "end": 2641
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2641,
    "end": 2642
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2643,
    "end": 2649
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2649,
    "end": 2650
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2651,
    "end": 2652
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2652,
    "end": 2653
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2654,
    "end": 2660
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2660,
    "end": 2661
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2662,
    "end": 2663
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2663,
    "end": 2664
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2665,
    "end": 2672
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2673,
    "end": 2674
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2674,
    "end": 2675
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2675,
    "end": 2676
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2698,
    "end": 2702
  },
  {
    "type": "Identifier",
    "value": "X3",
    "start": 2703,
    "end": 2705
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2705,
    "end": 2706
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2706,
    "end": 2707
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2707,
    "end": 2708
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2709,
    "end": 2710
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2711,
    "end": 2712
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2713,
    "end": 2720
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2721,
    "end": 2722
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2723,
    "end": 2724
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2724,
    "end": 2725
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2726,
    "end": 2727
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2727,
    "end": 2728
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2728,
    "end": 2729
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 2730,
    "end": 2735
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2736,
    "end": 2737
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2737,
    "end": 2738
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 2739,
    "end": 2741
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 2742,
    "end": 2746
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2746,
    "end": 2747
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2748,
    "end": 2749
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2749,
    "end": 2750
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2751,
    "end": 2752
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2752,
    "end": 2753
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2753,
    "end": 2754
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 2755,
    "end": 2760
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2761,
    "end": 2762
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2762,
    "end": 2763
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 2764,
    "end": 2766
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 2767,
    "end": 2771
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2772,
    "end": 2773
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 2774,
    "end": 2775
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2776,
    "end": 2777
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2778,
    "end": 2779
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 2780,
    "end": 2785
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2785,
    "end": 2786
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2788,
    "end": 2792
  },
  {
    "type": "Identifier",
    "value": "T50",
    "start": 2793,
    "end": 2796
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2797,
    "end": 2798
  },
  {
    "type": "Identifier",
    "value": "X3",
    "start": 2799,
    "end": 2801
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2801,
    "end": 2802
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2802,
    "end": 2803
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2803,
    "end": 2804
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2804,
    "end": 2805
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2805,
    "end": 2806
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2817,
    "end": 2821
  },
  {
    "type": "Identifier",
    "value": "T51",
    "start": 2822,
    "end": 2825
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2826,
    "end": 2827
  },
  {
    "type": "Identifier",
    "value": "X3",
    "start": 2828,
    "end": 2830
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2830,
    "end": 2831
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2831,
    "end": 2832
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2833,
    "end": 2834
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2834,
    "end": 2835
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2836,
    "end": 2837
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2837,
    "end": 2838
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2838,
    "end": 2839
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2840,
    "end": 2846
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2846,
    "end": 2847
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 2848,
    "end": 2850
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 2851,
    "end": 2855
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2856,
    "end": 2857
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2857,
    "end": 2858
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2858,
    "end": 2859
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2870,
    "end": 2874
  },
  {
    "type": "Identifier",
    "value": "T52",
    "start": 2875,
    "end": 2878
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2879,
    "end": 2880
  },
  {
    "type": "Identifier",
    "value": "X3",
    "start": 2881,
    "end": 2883
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2883,
    "end": 2884
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2884,
    "end": 2885
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2886,
    "end": 2887
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2887,
    "end": 2888
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2889,
    "end": 2890
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2890,
    "end": 2891
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2891,
    "end": 2892
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2893,
    "end": 2899
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2899,
    "end": 2900
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 2901,
    "end": 2903
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 2904,
    "end": 2908
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2908,
    "end": 2909
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2910,
    "end": 2911
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2911,
    "end": 2912
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2913,
    "end": 2914
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2914,
    "end": 2915
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2915,
    "end": 2916
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2917,
    "end": 2923
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2923,
    "end": 2924
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 2925,
    "end": 2927
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 2928,
    "end": 2932
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2933,
    "end": 2934
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2934,
    "end": 2935
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2935,
    "end": 2936
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2948,
    "end": 2952
  },
  {
    "type": "Identifier",
    "value": "T53",
    "start": 2953,
    "end": 2956
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2957,
    "end": 2958
  },
  {
    "type": "Identifier",
    "value": "X3",
    "start": 2959,
    "end": 2961
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2961,
    "end": 2962
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2962,
    "end": 2963
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2964,
    "end": 2965
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2965,
    "end": 2966
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2967,
    "end": 2968
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2968,
    "end": 2969
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2969,
    "end": 2970
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2971,
    "end": 2977
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2977,
    "end": 2978
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 2979,
    "end": 2981
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 2982,
    "end": 2986
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2986,
    "end": 2987
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2988,
    "end": 2989
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2989,
    "end": 2990
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2991,
    "end": 2992
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2992,
    "end": 2993
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2993,
    "end": 2994
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2995,
    "end": 3001
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3001,
    "end": 3002
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 3003,
    "end": 3005
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 3006,
    "end": 3010
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3011,
    "end": 3012
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3012,
    "end": 3013
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3013,
    "end": 3014
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3025,
    "end": 3029
  },
  {
    "type": "Identifier",
    "value": "T54",
    "start": 3030,
    "end": 3033
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3034,
    "end": 3035
  },
  {
    "type": "Identifier",
    "value": "X3",
    "start": 3036,
    "end": 3038
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3038,
    "end": 3039
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3039,
    "end": 3040
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 3041,
    "end": 3042
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3042,
    "end": 3043
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3044,
    "end": 3045
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3045,
    "end": 3046
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3046,
    "end": 3047
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 3048,
    "end": 3054
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3054,
    "end": 3055
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 3056,
    "end": 3058
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 3059,
    "end": 3063
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3063,
    "end": 3064
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 3065,
    "end": 3066
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3066,
    "end": 3067
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3068,
    "end": 3069
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3069,
    "end": 3070
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 3071,
    "end": 3073
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 3074,
    "end": 3078
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3079,
    "end": 3080
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3080,
    "end": 3081
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3081,
    "end": 3082
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3095,
    "end": 3099
  },
  {
    "type": "Identifier",
    "value": "T60",
    "start": 3100,
    "end": 3103
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3104,
    "end": 3105
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3106,
    "end": 3111
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3112,
    "end": 3113
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3113,
    "end": 3114
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3125,
    "end": 3129
  },
  {
    "type": "Identifier",
    "value": "T61",
    "start": 3130,
    "end": 3133
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3133,
    "end": 3134
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3134,
    "end": 3135
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3135,
    "end": 3136
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3137,
    "end": 3138
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3139,
    "end": 3140
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3140,
    "end": 3145
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 3146,
    "end": 3147
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3147,
    "end": 3148
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3149,
    "end": 3156
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3157,
    "end": 3162
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 3163,
    "end": 3164
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3165,
    "end": 3166
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3167,
    "end": 3172
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 3173,
    "end": 3174
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3175,
    "end": 3176
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3177,
    "end": 3182
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 3183,
    "end": 3184
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3184,
    "end": 3185
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3196,
    "end": 3200
  },
  {
    "type": "Identifier",
    "value": "T62",
    "start": 3201,
    "end": 3204
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3204,
    "end": 3205
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3205,
    "end": 3206
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3206,
    "end": 3207
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3208,
    "end": 3209
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3210,
    "end": 3211
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3212,
    "end": 3219
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3220,
    "end": 3221
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3221,
    "end": 3226
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3227,
    "end": 3228
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3228,
    "end": 3229
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3229,
    "end": 3230
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3230,
    "end": 3231
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3232,
    "end": 3233
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3234,
    "end": 3235
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3236,
    "end": 3237
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3238,
    "end": 3239
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3239,
    "end": 3240
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3251,
    "end": 3255
  },
  {
    "type": "Identifier",
    "value": "T63",
    "start": 3256,
    "end": 3259
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3259,
    "end": 3260
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3260,
    "end": 3261
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3261,
    "end": 3262
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3263,
    "end": 3264
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3265,
    "end": 3266
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3267,
    "end": 3274
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3275,
    "end": 3276
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3276,
    "end": 3277
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3277,
    "end": 3282
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 3283,
    "end": 3284
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3284,
    "end": 3285
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3286,
    "end": 3293
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3294,
    "end": 3299
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 3300,
    "end": 3301
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3302,
    "end": 3303
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3304,
    "end": 3309
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 3310,
    "end": 3311
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3312,
    "end": 3313
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3314,
    "end": 3319
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 3320,
    "end": 3321
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3321,
    "end": 3322
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3323,
    "end": 3324
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3325,
    "end": 3331
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3332,
    "end": 3333
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 3334,
    "end": 3340
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3340,
    "end": 3341
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3343,
    "end": 3347
  },
  {
    "type": "Identifier",
    "value": "T70",
    "start": 3348,
    "end": 3351
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3351,
    "end": 3352
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3352,
    "end": 3353
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3354,
    "end": 3361
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3362,
    "end": 3368
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3368,
    "end": 3369
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3370,
    "end": 3371
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3372,
    "end": 3373
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3374,
    "end": 3375
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3375,
    "end": 3376
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3377,
    "end": 3378
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3379,
    "end": 3380
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3380,
    "end": 3381
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3382,
    "end": 3386
  },
  {
    "type": "Identifier",
    "value": "T71",
    "start": 3387,
    "end": 3390
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3390,
    "end": 3391
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3391,
    "end": 3392
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3392,
    "end": 3393
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3394,
    "end": 3395
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3396,
    "end": 3397
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3398,
    "end": 3405
  },
  {
    "type": "Identifier",
    "value": "T70",
    "start": 3406,
    "end": 3409
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3409,
    "end": 3410
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3410,
    "end": 3415
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3416,
    "end": 3417
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3417,
    "end": 3418
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3419,
    "end": 3420
  },
  {
    "type": "Identifier",
    "value": "T70",
    "start": 3421,
    "end": 3424
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3424,
    "end": 3425
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3425,
    "end": 3426
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3426,
    "end": 3427
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3428,
    "end": 3429
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 3430,
    "end": 3435
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3435,
    "end": 3436
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3438,
    "end": 3442
  },
  {
    "type": "Identifier",
    "value": "T72",
    "start": 3443,
    "end": 3446
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3446,
    "end": 3447
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3447,
    "end": 3448
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3449,
    "end": 3456
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 3457,
    "end": 3463
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3463,
    "end": 3464
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3465,
    "end": 3466
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3467,
    "end": 3468
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 3469,
    "end": 3470
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3470,
    "end": 3471
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3472,
    "end": 3473
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3474,
    "end": 3475
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3475,
    "end": 3476
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3477,
    "end": 3481
  },
  {
    "type": "Identifier",
    "value": "T73",
    "start": 3482,
    "end": 3485
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3485,
    "end": 3486
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3486,
    "end": 3487
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3487,
    "end": 3488
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3489,
    "end": 3490
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3491,
    "end": 3492
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3493,
    "end": 3500
  },
  {
    "type": "Identifier",
    "value": "T72",
    "start": 3501,
    "end": 3504
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3504,
    "end": 3505
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3505,
    "end": 3510
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3511,
    "end": 3512
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3512,
    "end": 3513
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3514,
    "end": 3515
  },
  {
    "type": "Identifier",
    "value": "T70",
    "start": 3516,
    "end": 3519
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3519,
    "end": 3520
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3520,
    "end": 3521
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3521,
    "end": 3522
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3523,
    "end": 3524
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 3525,
    "end": 3530
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3530,
    "end": 3531
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3543,
    "end": 3547
  },
  {
    "type": "Identifier",
    "value": "T74",
    "start": 3548,
    "end": 3551
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3551,
    "end": 3552
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3552,
    "end": 3553
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3554,
    "end": 3561
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 3562,
    "end": 3568
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3568,
    "end": 3569
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3570,
    "end": 3571
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3572,
    "end": 3579
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3580,
    "end": 3586
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3586,
    "end": 3587
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3588,
    "end": 3589
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3590,
    "end": 3591
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3592,
    "end": 3593
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3593,
    "end": 3594
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3595,
    "end": 3596
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3596,
    "end": 3597
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 3598,
    "end": 3599
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3599,
    "end": 3600
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3601,
    "end": 3602
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3603,
    "end": 3604
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3604,
    "end": 3605
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3606,
    "end": 3610
  },
  {
    "type": "Identifier",
    "value": "T75",
    "start": 3611,
    "end": 3614
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3614,
    "end": 3615
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3615,
    "end": 3616
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3616,
    "end": 3617
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3618,
    "end": 3619
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3620,
    "end": 3621
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3622,
    "end": 3629
  },
  {
    "type": "Identifier",
    "value": "T74",
    "start": 3630,
    "end": 3633
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3633,
    "end": 3634
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3634,
    "end": 3639
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3640,
    "end": 3641
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3641,
    "end": 3642
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3643,
    "end": 3648
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3649,
    "end": 3650
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3650,
    "end": 3651
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3652,
    "end": 3653
  },
  {
    "type": "Identifier",
    "value": "T70",
    "start": 3654,
    "end": 3657
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3657,
    "end": 3658
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3658,
    "end": 3659
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3659,
    "end": 3660
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3661,
    "end": 3662
  },
  {
    "type": "Identifier",
    "value": "T72",
    "start": 3663,
    "end": 3666
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3666,
    "end": 3667
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3667,
    "end": 3668
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3668,
    "end": 3669
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3670,
    "end": 3671
  },
  {
    "type": "Identifier",
    "value": "T74",
    "start": 3672,
    "end": 3675
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3675,
    "end": 3676
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3676,
    "end": 3677
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3677,
    "end": 3678
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3679,
    "end": 3680
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3680,
    "end": 3681
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3682,
    "end": 3683
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 3684,
    "end": 3689
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3689,
    "end": 3690
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3692,
    "end": 3696
  },
  {
    "type": "Identifier",
    "value": "T76",
    "start": 3697,
    "end": 3700
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3700,
    "end": 3701
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3701,
    "end": 3702
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3703,
    "end": 3710
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3711,
    "end": 3712
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3712,
    "end": 3713
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3713,
    "end": 3714
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3714,
    "end": 3715
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3716,
    "end": 3717
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3718,
    "end": 3725
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3726,
    "end": 3727
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3727,
    "end": 3728
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3729,
    "end": 3730
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3731,
    "end": 3732
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3733,
    "end": 3734
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3734,
    "end": 3735
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3736,
    "end": 3737
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3738,
    "end": 3739
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3739,
    "end": 3740
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3741,
    "end": 3745
  },
  {
    "type": "Identifier",
    "value": "T77",
    "start": 3746,
    "end": 3749
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3749,
    "end": 3750
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3750,
    "end": 3751
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3751,
    "end": 3752
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3753,
    "end": 3754
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3755,
    "end": 3756
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3757,
    "end": 3764
  },
  {
    "type": "Identifier",
    "value": "T76",
    "start": 3765,
    "end": 3768
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3768,
    "end": 3769
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3769,
    "end": 3774
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 3775,
    "end": 3776
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3776,
    "end": 3777
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3778,
    "end": 3783
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 3784,
    "end": 3785
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3785,
    "end": 3786
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3787,
    "end": 3788
  },
  {
    "type": "Identifier",
    "value": "T76",
    "start": 3789,
    "end": 3792
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3792,
    "end": 3793
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 3793,
    "end": 3794
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3794,
    "end": 3795
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 3796,
    "end": 3797
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3797,
    "end": 3798
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3799,
    "end": 3800
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 3801,
    "end": 3806
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3806,
    "end": 3807
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3808,
    "end": 3812
  },
  {
    "type": "Identifier",
    "value": "T78",
    "start": 3813,
    "end": 3816
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3816,
    "end": 3817
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3817,
    "end": 3818
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3818,
    "end": 3819
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3820,
    "end": 3821
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3822,
    "end": 3823
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3824,
    "end": 3831
  },
  {
    "type": "Identifier",
    "value": "T76",
    "start": 3832,
    "end": 3835
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3835,
    "end": 3836
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3836,
    "end": 3841
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 3842,
    "end": 3843
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3843,
    "end": 3844
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3845,
    "end": 3850
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 3851,
    "end": 3852
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3852,
    "end": 3853
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3854,
    "end": 3855
  },
  {
    "type": "Identifier",
    "value": "T76",
    "start": 3856,
    "end": 3859
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3859,
    "end": 3860
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 3860,
    "end": 3861
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3861,
    "end": 3862
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 3863,
    "end": 3864
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3864,
    "end": 3865
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3866,
    "end": 3867
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 3868,
    "end": 3873
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3873,
    "end": 3874
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3876,
    "end": 3880
  },
  {
    "type": "Identifier",
    "value": "Foo",
    "start": 3881,
    "end": 3884
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3884,
    "end": 3885
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3885,
    "end": 3886
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3887,
    "end": 3894
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3895,
    "end": 3901
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3901,
    "end": 3902
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3903,
    "end": 3904
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3905,
    "end": 3912
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3913,
    "end": 3914
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3914,
    "end": 3915
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3916,
    "end": 3917
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3918,
    "end": 3919
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3919,
    "end": 3920
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3920,
    "end": 3921
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3922,
    "end": 3923
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3923,
    "end": 3924
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3924,
    "end": 3925
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3926,
    "end": 3930
  },
  {
    "type": "Identifier",
    "value": "Bar",
    "start": 3931,
    "end": 3934
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3934,
    "end": 3935
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3935,
    "end": 3936
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3936,
    "end": 3937
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3938,
    "end": 3939
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3940,
    "end": 3941
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3942,
    "end": 3949
  },
  {
    "type": "Identifier",
    "value": "Foo",
    "start": 3950,
    "end": 3953
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3953,
    "end": 3954
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3954,
    "end": 3959
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 3960,
    "end": 3961
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3961,
    "end": 3962
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 3963,
    "end": 3968
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 3969,
    "end": 3970
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3970,
    "end": 3971
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3972,
    "end": 3973
  },
  {
    "type": "Identifier",
    "value": "Foo",
    "start": 3974,
    "end": 3977
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3977,
    "end": 3978
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 3978,
    "end": 3979
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3979,
    "end": 3980
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 3981,
    "end": 3982
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3982,
    "end": 3983
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3984,
    "end": 3985
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 3986,
    "end": 3991
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3991,
    "end": 3992
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3994,
    "end": 3998
  },
  {
    "type": "Identifier",
    "value": "T90",
    "start": 3999,
    "end": 4002
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4003,
    "end": 4004
  },
  {
    "type": "Identifier",
    "value": "Bar",
    "start": 4005,
    "end": 4008
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4008,
    "end": 4009
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4009,
    "end": 4010
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 4010,
    "end": 4016
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4016,
    "end": 4017
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 4018,
    "end": 4024
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4024,
    "end": 4025
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4025,
    "end": 4026
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4026,
    "end": 4027
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 4049,
    "end": 4053
  },
  {
    "type": "Identifier",
    "value": "T91",
    "start": 4054,
    "end": 4057
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4058,
    "end": 4059
  },
  {
    "type": "Identifier",
    "value": "Bar",
    "start": 4060,
    "end": 4063
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4063,
    "end": 4064
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4064,
    "end": 4065
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 4065,
    "end": 4071
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4071,
    "end": 4072
  },
  {
    "type": "String",
    "value": "\"a\"",
    "start": 4073,
    "end": 4076
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4076,
    "end": 4077
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4077,
    "end": 4078
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4078,
    "end": 4079
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 4098,
    "end": 4102
  },
  {
    "type": "Identifier",
    "value": "T92",
    "start": 4103,
    "end": 4106
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4107,
    "end": 4108
  },
  {
    "type": "Identifier",
    "value": "Bar",
    "start": 4109,
    "end": 4112
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4112,
    "end": 4113
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4113,
    "end": 4114
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 4114,
    "end": 4120
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4120,
    "end": 4121
  },
  {
    "type": "String",
    "value": "\"a\"",
    "start": 4122,
    "end": 4125
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4125,
    "end": 4126
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4127,
    "end": 4128
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 4129,
    "end": 4130
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 4131,
    "end": 4132
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4132,
    "end": 4133
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 4134,
    "end": 4140
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 4141,
    "end": 4142
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4142,
    "end": 4143
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4143,
    "end": 4144
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 4163,
    "end": 4167
  },
  {
    "type": "Identifier",
    "value": "T93",
    "start": 4168,
    "end": 4171
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4172,
    "end": 4173
  },
  {
    "type": "Identifier",
    "value": "Bar",
    "start": 4174,
    "end": 4177
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4177,
    "end": 4178
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4178,
    "end": 4179
  },
  {
    "type": "String",
    "value": "\"a\"",
    "start": 4179,
    "end": 4182
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4182,
    "end": 4183
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 4184,
    "end": 4190
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4190,
    "end": 4191
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4191,
    "end": 4192
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4192,
    "end": 4193
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 4204,
    "end": 4208
  },
  {
    "type": "Identifier",
    "value": "T94",
    "start": 4209,
    "end": 4212
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4213,
    "end": 4214
  },
  {
    "type": "Identifier",
    "value": "Bar",
    "start": 4215,
    "end": 4218
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4218,
    "end": 4219
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4219,
    "end": 4220
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 4220,
    "end": 4226
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4226,
    "end": 4227
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 4228,
    "end": 4234
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4234,
    "end": 4235
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4235,
    "end": 4236
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4236,
    "end": 4237
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 4273,
    "end": 4277
  },
  {
    "type": "Identifier",
    "value": "JsonifiedObject",
    "start": 4278,
    "end": 4293
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4293,
    "end": 4294
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4294,
    "end": 4295
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 4296,
    "end": 4303
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 4304,
    "end": 4310
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4310,
    "end": 4311
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4312,
    "end": 4313
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 4314,
    "end": 4315
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4316,
    "end": 4317
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 4317,
    "end": 4318
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 4319,
    "end": 4321
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4322,
    "end": 4327
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4328,
    "end": 4329
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4329,
    "end": 4330
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4330,
    "end": 4331
  },
  {
    "type": "Identifier",
    "value": "Jsonified",
    "start": 4332,
    "end": 4341
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4341,
    "end": 4342
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4342,
    "end": 4343
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4343,
    "end": 4344
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 4344,
    "end": 4345
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4345,
    "end": 4346
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4346,
    "end": 4347
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 4348,
    "end": 4349
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4349,
    "end": 4350
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 4352,
    "end": 4356
  },
  {
    "type": "Identifier",
    "value": "Jsonified",
    "start": 4357,
    "end": 4366
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4366,
    "end": 4367
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4367,
    "end": 4368
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4368,
    "end": 4369
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4370,
    "end": 4371
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4376,
    "end": 4377
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 4378,
    "end": 4385
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 4386,
    "end": 4392
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 4393,
    "end": 4394
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 4395,
    "end": 4401
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 4402,
    "end": 4403
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 4404,
    "end": 4411
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 4412,
    "end": 4413
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4414,
    "end": 4418
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 4419,
    "end": 4420
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4421,
    "end": 4422
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4427,
    "end": 4428
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4429,
    "end": 4430
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 4431,
    "end": 4438
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 4439,
    "end": 4448
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 4449,
    "end": 4450
  },
  {
    "type": "Identifier",
    "value": "Function",
    "start": 4451,
    "end": 4459
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 4460,
    "end": 4461
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 4462,
    "end": 4467
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4511,
    "end": 4512
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4513,
    "end": 4514
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 4515,
    "end": 4522
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 4523,
    "end": 4524
  },
  {
    "type": "Identifier",
    "value": "toJSON",
    "start": 4525,
    "end": 4531
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4531,
    "end": 4532
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4532,
    "end": 4533
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4533,
    "end": 4534
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 4535,
    "end": 4540
  },
  {
    "type": "Identifier",
    "value": "R",
    "start": 4541,
    "end": 4542
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 4543,
    "end": 4544
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 4545,
    "end": 4546
  },
  {
    "type": "Identifier",
    "value": "R",
    "start": 4547,
    "end": 4548
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4598,
    "end": 4599
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4600,
    "end": 4601
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 4602,
    "end": 4609
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 4610,
    "end": 4616
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 4617,
    "end": 4618
  },
  {
    "type": "Identifier",
    "value": "JsonifiedObject",
    "start": 4619,
    "end": 4634
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4634,
    "end": 4635
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 4635,
    "end": 4636
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4636,
    "end": 4637
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4642,
    "end": 4643
  },
  {
    "type": "String",
    "value": "\"what is this\"",
    "start": 4644,
    "end": 4658
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4658,
    "end": 4659
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 4661,
    "end": 4665
  },
  {
    "type": "Identifier",
    "value": "Example",
    "start": 4666,
    "end": 4673
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4674,
    "end": 4675
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 4676,
    "end": 4677
  },
  {
    "type": "Identifier",
    "value": "str",
    "start": 4682,
    "end": 4685
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4685,
    "end": 4686
  },
  {
    "type": "String",
    "value": "\"literalstring\"",
    "start": 4687,
    "end": 4702
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4702,
    "end": 4703
  },
  {
    "type": "Identifier",
    "value": "fn",
    "start": 4708,
    "end": 4710
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4710,
    "end": 4711
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4712,
    "end": 4713
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4713,
    "end": 4714
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 4715,
    "end": 4717
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 4718,
    "end": 4722
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4722,
    "end": 4723
  },
  {
    "type": "Identifier",
    "value": "date",
    "start": 4728,
    "end": 4732
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4732,
    "end": 4733
  },
  {
    "type": "Identifier",
    "value": "Date",
    "start": 4734,
    "end": 4738
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4738,
    "end": 4739
  },
  {
    "type": "Identifier",
    "value": "customClass",
    "start": 4744,
    "end": 4755
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4755,
    "end": 4756
  },
  {
    "type": "Identifier",
    "value": "MyClass",
    "start": 4757,
    "end": 4764
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4764,
    "end": 4765
  },
  {
    "type": "Identifier",
    "value": "obj",
    "start": 4770,
    "end": 4773
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4773,
    "end": 4774
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 4775,
    "end": 4776
  },
  {
    "type": "Identifier",
    "value": "prop",
    "start": 4785,
    "end": 4789
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4789,
    "end": 4790
  },
  {
    "type": "String",
    "value": "\"property\"",
    "start": 4791,
    "end": 4801
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4801,
    "end": 4802
  },
  {
    "type": "Identifier",
    "value": "clz",
    "start": 4811,
    "end": 4814
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4814,
    "end": 4815
  },
  {
    "type": "Identifier",
    "value": "MyClass",
    "start": 4816,
    "end": 4823
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4823,
    "end": 4824
  },
  {
    "type": "Identifier",
    "value": "nested",
    "start": 4833,
    "end": 4839
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4839,
    "end": 4840
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 4841,
    "end": 4842
  },
  {
    "type": "Identifier",
    "value": "attr",
    "start": 4843,
    "end": 4847
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4847,
    "end": 4848
  },
  {
    "type": "Identifier",
    "value": "Date",
    "start": 4849,
    "end": 4853
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 4854,
    "end": 4855
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 4860,
    "end": 4861
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 4861,
    "end": 4862
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 4863,
    "end": 4864
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 4866,
    "end": 4873
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 4874,
    "end": 4879
  },
  {
    "type": "Identifier",
    "value": "MyClass",
    "start": 4880,
    "end": 4887
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 4888,
    "end": 4889
  },
  {
    "type": "Identifier",
    "value": "toJSON",
    "start": 4894,
    "end": 4900
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4900,
    "end": 4901
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4901,
    "end": 4902
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4902,
    "end": 4903
  },
  {
    "type": "String",
    "value": "\"correct\"",
    "start": 4904,
    "end": 4913
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4913,
    "end": 4914
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 4915,
    "end": 4916
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 4918,
    "end": 4922
  },
  {
    "type": "Identifier",
    "value": "JsonifiedExample",
    "start": 4923,
    "end": 4939
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 4940,
    "end": 4941
  },
  {
    "type": "Identifier",
    "value": "Jsonified",
    "start": 4942,
    "end": 4951
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4951,
    "end": 4952
  },
  {
    "type": "Identifier",
    "value": "Example",
    "start": 4952,
    "end": 4959
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4959,
    "end": 4960
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4960,
    "end": 4961
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 4962,
    "end": 4969
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 4970,
    "end": 4973
  },
  {
    "type": "Identifier",
    "value": "ex",
    "start": 4974,
    "end": 4976
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 4976,
    "end": 4977
  },
  {
    "type": "Identifier",
    "value": "JsonifiedExample",
    "start": 4978,
    "end": 4994
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4994,
    "end": 4995
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 4996,
    "end": 5001
  },
  {
    "type": "Identifier",
    "value": "z1",
    "start": 5002,
    "end": 5004
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5004,
    "end": 5005
  },
  {
    "type": "String",
    "value": "\"correct\"",
    "start": 5006,
    "end": 5015
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5016,
    "end": 5017
  },
  {
    "type": "Identifier",
    "value": "ex",
    "start": 5018,
    "end": 5020
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 5020,
    "end": 5021
  },
  {
    "type": "Identifier",
    "value": "customClass",
    "start": 5021,
    "end": 5032
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5032,
    "end": 5033
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 5034,
    "end": 5039
  },
  {
    "type": "Identifier",
    "value": "z2",
    "start": 5040,
    "end": 5042
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5042,
    "end": 5043
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 5044,
    "end": 5050
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5051,
    "end": 5052
  },
  {
    "type": "Identifier",
    "value": "ex",
    "start": 5053,
    "end": 5055
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 5055,
    "end": 5056
  },
  {
    "type": "Identifier",
    "value": "obj",
    "start": 5056,
    "end": 5059
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 5059,
    "end": 5060
  },
  {
    "type": "Identifier",
    "value": "nested",
    "start": 5060,
    "end": 5066
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 5066,
    "end": 5067
  },
  {
    "type": "Identifier",
    "value": "attr",
    "start": 5067,
    "end": 5071
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5071,
    "end": 5072
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5097,
    "end": 5101
  },
  {
    "type": "Identifier",
    "value": "A1",
    "start": 5102,
    "end": 5104
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5104,
    "end": 5105
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5105,
    "end": 5106
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5106,
    "end": 5107
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5108,
    "end": 5109
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5110,
    "end": 5117
  },
  {
    "type": "Identifier",
    "value": "A1",
    "start": 5118,
    "end": 5120
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5120,
    "end": 5121
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 5121,
    "end": 5124
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5124,
    "end": 5125
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 5126,
    "end": 5129
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5129,
    "end": 5130
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5130,
    "end": 5131
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5132,
    "end": 5133
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 5134,
    "end": 5135
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5135,
    "end": 5136
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5136,
    "end": 5137
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5138,
    "end": 5139
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 5139,
    "end": 5140
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5140,
    "end": 5141
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5142,
    "end": 5146
  },
  {
    "type": "Identifier",
    "value": "B1",
    "start": 5147,
    "end": 5149
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5149,
    "end": 5150
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 5150,
    "end": 5151
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5151,
    "end": 5152
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5153,
    "end": 5154
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 5155,
    "end": 5156
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5157,
    "end": 5164
  },
  {
    "type": "Identifier",
    "value": "A1",
    "start": 5165,
    "end": 5167
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5167,
    "end": 5168
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 5168,
    "end": 5173
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5174,
    "end": 5175
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5175,
    "end": 5176
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 5177,
    "end": 5182
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5183,
    "end": 5184
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5184,
    "end": 5185
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 5186,
    "end": 5187
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 5188,
    "end": 5189
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5189,
    "end": 5190
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5190,
    "end": 5191
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5192,
    "end": 5193
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 5193,
    "end": 5194
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5195,
    "end": 5196
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 5197,
    "end": 5202
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5202,
    "end": 5203
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5205,
    "end": 5209
  },
  {
    "type": "Identifier",
    "value": "A2",
    "start": 5210,
    "end": 5212
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5212,
    "end": 5213
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5213,
    "end": 5214
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5214,
    "end": 5215
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5216,
    "end": 5217
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5218,
    "end": 5225
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 5226,
    "end": 5230
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5230,
    "end": 5231
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5232,
    "end": 5233
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 5234,
    "end": 5235
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5235,
    "end": 5236
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5236,
    "end": 5237
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5238,
    "end": 5239
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 5239,
    "end": 5240
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5240,
    "end": 5241
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5242,
    "end": 5246
  },
  {
    "type": "Identifier",
    "value": "B2",
    "start": 5247,
    "end": 5249
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5249,
    "end": 5250
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 5250,
    "end": 5251
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5251,
    "end": 5252
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5253,
    "end": 5254
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 5255,
    "end": 5256
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5257,
    "end": 5264
  },
  {
    "type": "Identifier",
    "value": "A2",
    "start": 5265,
    "end": 5267
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5267,
    "end": 5268
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 5268,
    "end": 5273
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5274,
    "end": 5275
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5275,
    "end": 5276
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 5277,
    "end": 5282
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5283,
    "end": 5284
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5284,
    "end": 5285
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 5286,
    "end": 5287
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 5288,
    "end": 5289
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5289,
    "end": 5290
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5290,
    "end": 5291
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5292,
    "end": 5293
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 5293,
    "end": 5294
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5295,
    "end": 5296
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 5297,
    "end": 5302
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5302,
    "end": 5303
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5304,
    "end": 5308
  },
  {
    "type": "Identifier",
    "value": "C2",
    "start": 5309,
    "end": 5311
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5311,
    "end": 5312
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 5312,
    "end": 5313
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5313,
    "end": 5314
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5315,
    "end": 5316
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5317,
    "end": 5324
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 5325,
    "end": 5329
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5329,
    "end": 5330
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5331,
    "end": 5332
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 5333,
    "end": 5334
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5335,
    "end": 5342
  },
  {
    "type": "Identifier",
    "value": "A2",
    "start": 5343,
    "end": 5345
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5345,
    "end": 5346
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 5346,
    "end": 5351
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5352,
    "end": 5353
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5353,
    "end": 5354
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5355,
    "end": 5356
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5356,
    "end": 5357
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 5358,
    "end": 5359
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 5360,
    "end": 5361
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5361,
    "end": 5362
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5362,
    "end": 5363
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5364,
    "end": 5365
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 5365,
    "end": 5366
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5367,
    "end": 5368
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 5369,
    "end": 5374
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5374,
    "end": 5375
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5399,
    "end": 5403
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 5404,
    "end": 5405
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5405,
    "end": 5406
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5406,
    "end": 5407
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5407,
    "end": 5408
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5409,
    "end": 5410
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5411,
    "end": 5412
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5413,
    "end": 5420
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 5421,
    "end": 5427
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 5428,
    "end": 5429
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 5430,
    "end": 5431
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 5432,
    "end": 5433
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 5433,
    "end": 5434
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 5435,
    "end": 5437
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5438,
    "end": 5439
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 5439,
    "end": 5440
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5440,
    "end": 5441
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 5442,
    "end": 5446
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5446,
    "end": 5447
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 5448,
    "end": 5449
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5450,
    "end": 5451
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5452,
    "end": 5453
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5453,
    "end": 5454
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5455,
    "end": 5459
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 5460,
    "end": 5461
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5461,
    "end": 5462
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5462,
    "end": 5463
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5463,
    "end": 5464
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5465,
    "end": 5466
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 5467,
    "end": 5473
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5474,
    "end": 5481
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5482,
    "end": 5483
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 5484,
    "end": 5485
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 5486,
    "end": 5487
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 5488,
    "end": 5489
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 5489,
    "end": 5490
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 5491,
    "end": 5493
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5494,
    "end": 5495
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 5495,
    "end": 5496
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5496,
    "end": 5497
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 5498,
    "end": 5502
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5502,
    "end": 5503
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 5504,
    "end": 5505
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5506,
    "end": 5507
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5508,
    "end": 5509
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5509,
    "end": 5510
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5544,
    "end": 5548
  },
  {
    "type": "Identifier",
    "value": "MatchingKeys",
    "start": 5549,
    "end": 5561
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5561,
    "end": 5562
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5562,
    "end": 5563
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5563,
    "end": 5564
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5565,
    "end": 5566
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5566,
    "end": 5567
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 5568,
    "end": 5569
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5570,
    "end": 5577
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 5578,
    "end": 5583
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5584,
    "end": 5585
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5586,
    "end": 5587
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 5588,
    "end": 5593
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5594,
    "end": 5595
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5595,
    "end": 5596
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5597,
    "end": 5598
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 5603,
    "end": 5604
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5605,
    "end": 5612
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 5613,
    "end": 5618
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5619,
    "end": 5620
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 5621,
    "end": 5622
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5623,
    "end": 5624
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 5624,
    "end": 5625
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 5625,
    "end": 5626
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 5626,
    "end": 5627
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5628,
    "end": 5635
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5636,
    "end": 5637
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 5638,
    "end": 5639
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 5640,
    "end": 5641
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5642,
    "end": 5643
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 5644,
    "end": 5649
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5650,
    "end": 5651
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 5652,
    "end": 5657
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5657,
    "end": 5658
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5660,
    "end": 5664
  },
  {
    "type": "Identifier",
    "value": "VoidKeys",
    "start": 5665,
    "end": 5673
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5673,
    "end": 5674
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5674,
    "end": 5675
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5675,
    "end": 5676
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5677,
    "end": 5678
  },
  {
    "type": "Identifier",
    "value": "MatchingKeys",
    "start": 5679,
    "end": 5691
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5691,
    "end": 5692
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5692,
    "end": 5693
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5693,
    "end": 5694
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 5695,
    "end": 5699
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5699,
    "end": 5700
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5700,
    "end": 5701
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 5703,
    "end": 5712
  },
  {
    "type": "Identifier",
    "value": "test",
    "start": 5713,
    "end": 5717
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 5718,
    "end": 5719
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 5724,
    "end": 5725
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5725,
    "end": 5726
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 5727,
    "end": 5728
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5728,
    "end": 5729
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 5734,
    "end": 5735
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5735,
    "end": 5736
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 5737,
    "end": 5741
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 5742,
    "end": 5743
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5745,
    "end": 5749
  },
  {
    "type": "Identifier",
    "value": "T80",
    "start": 5750,
    "end": 5753
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5754,
    "end": 5755
  },
  {
    "type": "Identifier",
    "value": "MatchingKeys",
    "start": 5756,
    "end": 5768
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5768,
    "end": 5769
  },
  {
    "type": "Identifier",
    "value": "test",
    "start": 5769,
    "end": 5773
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 5773,
    "end": 5774
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 5775,
    "end": 5779
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5779,
    "end": 5780
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5780,
    "end": 5781
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5782,
    "end": 5786
  },
  {
    "type": "Identifier",
    "value": "T81",
    "start": 5787,
    "end": 5790
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5791,
    "end": 5792
  },
  {
    "type": "Identifier",
    "value": "VoidKeys",
    "start": 5793,
    "end": 5801
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5801,
    "end": 5802
  },
  {
    "type": "Identifier",
    "value": "test",
    "start": 5802,
    "end": 5806
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5806,
    "end": 5807
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5807,
    "end": 5808
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5832,
    "end": 5836
  },
  {
    "type": "Identifier",
    "value": "MustBeString",
    "start": 5837,
    "end": 5849
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5849,
    "end": 5850
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5850,
    "end": 5851
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5852,
    "end": 5859
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 5860,
    "end": 5866
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5866,
    "end": 5867
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5868,
    "end": 5869
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5870,
    "end": 5871
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5871,
    "end": 5872
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5873,
    "end": 5877
  },
  {
    "type": "Identifier",
    "value": "EnsureIsString",
    "start": 5878,
    "end": 5892
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5892,
    "end": 5893
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5893,
    "end": 5894
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5894,
    "end": 5895
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5896,
    "end": 5897
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 5898,
    "end": 5899
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 5900,
    "end": 5907
  },
  {
    "type": "Identifier",
    "value": "MustBeString",
    "start": 5908,
    "end": 5920
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5920,
    "end": 5921
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 5921,
    "end": 5926
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5927,
    "end": 5928
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5928,
    "end": 5929
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 5930,
    "end": 5931
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 5932,
    "end": 5933
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 5934,
    "end": 5935
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 5936,
    "end": 5941
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5941,
    "end": 5942
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5944,
    "end": 5948
  },
  {
    "type": "Identifier",
    "value": "Test1",
    "start": 5949,
    "end": 5954
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 5955,
    "end": 5956
  },
  {
    "type": "Identifier",
    "value": "EnsureIsString",
    "start": 5957,
    "end": 5971
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 5971,
    "end": 5972
  },
  {
    "type": "String",
    "value": "\"hello\"",
    "start": 5972,
    "end": 5979
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 5979,
    "end": 5980
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 5980,
    "end": 5981
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 5994,
    "end": 5998
  },
  {
    "type": "Identifier",
    "value": "Test2",
    "start": 5999,
    "end": 6004
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 6005,
    "end": 6006
  },
  {
    "type": "Identifier",
    "value": "EnsureIsString",
    "start": 6007,
    "end": 6021
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6021,
    "end": 6022
  },
  {
    "type": "Numeric",
    "value": "42",
    "start": 6022,
    "end": 6024
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6024,
    "end": 6025
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 6025,
    "end": 6026
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 6061,
    "end": 6069
  },
  {
    "type": "Identifier",
    "value": "invoker",
    "start": 6070,
    "end": 6077
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6078,
    "end": 6079
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 6079,
    "end": 6080
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 6081,
    "end": 6088
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 6089,
    "end": 6095
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 6096,
    "end": 6097
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 6098,
    "end": 6104
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 6105,
    "end": 6106
  },
  {
    "type": "Identifier",
    "value": "symbol",
    "start": 6107,
    "end": 6113
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 6113,
    "end": 6114
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 6115,
    "end": 6116
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 6117,
    "end": 6124
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 6125,
    "end": 6128
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 6128,
    "end": 6129
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 6129,
    "end": 6130
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6130,
    "end": 6131
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6132,
    "end": 6133
  },
  {
    "type": "Identifier",
    "value": "key",
    "start": 6133,
    "end": 6136
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6136,
    "end": 6137
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 6138,
    "end": 6139
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 6139,
    "end": 6140
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 6141,
    "end": 6144
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 6144,
    "end": 6148
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6148,
    "end": 6149
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 6150,
    "end": 6151
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6151,
    "end": 6152
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 6153,
    "end": 6154
  },
  {
    "type": "Keyword",
    "value": "return",
    "start": 6159,
    "end": 6165
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6166,
    "end": 6167
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6167,
    "end": 6168
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 6169,
    "end": 6176
  },
  {
    "type": "Identifier",
    "value": "Record",
    "start": 6177,
    "end": 6183
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6183,
    "end": 6184
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 6184,
    "end": 6185
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 6185,
    "end": 6186
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6187,
    "end": 6188
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 6188,
    "end": 6191
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 6191,
    "end": 6195
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6195,
    "end": 6196
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 6197,
    "end": 6198
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6198,
    "end": 6199
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 6200,
    "end": 6202
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 6203,
    "end": 6206
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6206,
    "end": 6207
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6207,
    "end": 6208
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6209,
    "end": 6210
  },
  {
    "type": "Identifier",
    "value": "obj",
    "start": 6210,
    "end": 6213
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6213,
    "end": 6214
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6215,
    "end": 6216
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6216,
    "end": 6217
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6217,
    "end": 6218
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 6219,
    "end": 6229
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6229,
    "end": 6230
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6230,
    "end": 6231
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 6231,
    "end": 6232
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 6232,
    "end": 6233
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 6233,
    "end": 6234
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6234,
    "end": 6235
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 6236,
    "end": 6238
  },
  {
    "type": "Identifier",
    "value": "obj",
    "start": 6239,
    "end": 6242
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 6242,
    "end": 6243
  },
  {
    "type": "Identifier",
    "value": "key",
    "start": 6243,
    "end": 6246
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 6246,
    "end": 6247
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6247,
    "end": 6248
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 6248,
    "end": 6251
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 6251,
    "end": 6255
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6255,
    "end": 6256
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 6257,
    "end": 6258
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 6260,
    "end": 6265
  },
  {
    "type": "Identifier",
    "value": "result",
    "start": 6266,
    "end": 6272
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 6273,
    "end": 6274
  },
  {
    "type": "Identifier",
    "value": "invoker",
    "start": 6275,
    "end": 6282
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6282,
    "end": 6283
  },
  {
    "type": "String",
    "value": "'test'",
    "start": 6283,
    "end": 6289
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 6289,
    "end": 6290
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 6291,
    "end": 6295
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6295,
    "end": 6296
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6296,
    "end": 6297
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 6297,
    "end": 6298
  },
  {
    "type": "Identifier",
    "value": "test",
    "start": 6299,
    "end": 6303
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6303,
    "end": 6304
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6305,
    "end": 6306
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 6306,
    "end": 6307
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6307,
    "end": 6308
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 6309,
    "end": 6316
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6316,
    "end": 6317
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 6318,
    "end": 6320
  },
  {
    "type": "Numeric",
    "value": "123",
    "start": 6321,
    "end": 6324
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 6325,
    "end": 6326
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6326,
    "end": 6327
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 6329,
    "end": 6333
  },
  {
    "type": "Identifier",
    "value": "Foo2",
    "start": 6334,
    "end": 6338
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6338,
    "end": 6339
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 6339,
    "end": 6340
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 6341,
    "end": 6348
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 6349,
    "end": 6352
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 6352,
    "end": 6353
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 6353,
    "end": 6354
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6354,
    "end": 6355
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 6356,
    "end": 6357
  },
  {
    "type": "Identifier",
    "value": "ReturnType",
    "start": 6358,
    "end": 6368
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6368,
    "end": 6369
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6369,
    "end": 6370
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 6370,
    "end": 6373
  },
  {
    "type": "Identifier",
    "value": "args",
    "start": 6373,
    "end": 6377
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6377,
    "end": 6378
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 6379,
    "end": 6380
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6380,
    "end": 6381
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 6382,
    "end": 6384
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 6385,
    "end": 6391
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6391,
    "end": 6392
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 6392,
    "end": 6393
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 6528,
    "end": 6535
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 6536,
    "end": 6544
  },
  {
    "type": "Identifier",
    "value": "inferFromConditional",
    "start": 6545,
    "end": 6565
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6565,
    "end": 6566
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6566,
    "end": 6567
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6567,
    "end": 6568
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6568,
    "end": 6569
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 6569,
    "end": 6574
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6574,
    "end": 6575
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6576,
    "end": 6577
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 6578,
    "end": 6585
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 6586,
    "end": 6593
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 6594,
    "end": 6595
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6596,
    "end": 6597
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6598,
    "end": 6599
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 6600,
    "end": 6605
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6605,
    "end": 6606
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6606,
    "end": 6607
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6608,
    "end": 6609
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 6609,
    "end": 6610
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 6612,
    "end": 6620
  },
  {
    "type": "Identifier",
    "value": "f100",
    "start": 6621,
    "end": 6625
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6625,
    "end": 6626
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 6626,
    "end": 6627
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6627,
    "end": 6628
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6628,
    "end": 6629
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 6629,
    "end": 6634
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6634,
    "end": 6635
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 6636,
    "end": 6637
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 6638,
    "end": 6645
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 6646,
    "end": 6653
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 6654,
    "end": 6655
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 6656,
    "end": 6657
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6658,
    "end": 6659
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 6660,
    "end": 6665
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 6665,
    "end": 6666
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 6667,
    "end": 6675
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6675,
    "end": 6676
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 6677,
    "end": 6678
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6678,
    "end": 6679
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 6680,
    "end": 6681
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 6686,
    "end": 6691
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 6692,
    "end": 6700
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 6701,
    "end": 6702
  },
  {
    "type": "Identifier",
    "value": "inferFromConditional",
    "start": 6703,
    "end": 6723
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6723,
    "end": 6724
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 6724,
    "end": 6729
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6729,
    "end": 6730
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 6730,
    "end": 6731
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 6736,
    "end": 6741
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 6742,
    "end": 6748
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6748,
    "end": 6749
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 6750,
    "end": 6756
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 6757,
    "end": 6765
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 6766,
    "end": 6767
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 6768,
    "end": 6776
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 6776,
    "end": 6777
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 6778,
    "end": 6779
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 6781,
    "end": 6785
  },
  {
    "type": "Identifier",
    "value": "Boxed",
    "start": 6786,
    "end": 6791
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6791,
    "end": 6792
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6792,
    "end": 6793
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6793,
    "end": 6794
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 6795,
    "end": 6796
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 6797,
    "end": 6798
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 6799,
    "end": 6804
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6804,
    "end": 6805
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6806,
    "end": 6807
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 6808,
    "end": 6809
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 6809,
    "end": 6810
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 6811,
    "end": 6818
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 6819,
    "end": 6827
  },
  {
    "type": "Identifier",
    "value": "inferFromNestedConditional",
    "start": 6828,
    "end": 6854
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6854,
    "end": 6855
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 6855,
    "end": 6856
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 6856,
    "end": 6857
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6858,
    "end": 6859
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6859,
    "end": 6860
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6860,
    "end": 6861
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 6861,
    "end": 6866
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6866,
    "end": 6867
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 6868,
    "end": 6869
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 6870,
    "end": 6877
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 6878,
    "end": 6885
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 6886,
    "end": 6887
  },
  {
    "type": "Identifier",
    "value": "Boxed",
    "start": 6888,
    "end": 6893
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6893,
    "end": 6894
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6894,
    "end": 6895
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6895,
    "end": 6896
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6897,
    "end": 6898
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 6899,
    "end": 6904
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6904,
    "end": 6905
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6905,
    "end": 6906
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 6907,
    "end": 6908
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 6908,
    "end": 6909
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 6911,
    "end": 6919
  },
  {
    "type": "Identifier",
    "value": "f101",
    "start": 6920,
    "end": 6924
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6924,
    "end": 6925
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 6925,
    "end": 6926
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6926,
    "end": 6927
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 6927,
    "end": 6928
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 6928,
    "end": 6933
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6933,
    "end": 6934
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 6935,
    "end": 6936
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 6937,
    "end": 6944
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 6945,
    "end": 6952
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 6953,
    "end": 6954
  },
  {
    "type": "Identifier",
    "value": "Boxed",
    "start": 6955,
    "end": 6960
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 6960,
    "end": 6961
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 6961,
    "end": 6962
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 6962,
    "end": 6963
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6964,
    "end": 6965
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 6966,
    "end": 6971
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 6971,
    "end": 6972
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 6973,
    "end": 6981
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 6981,
    "end": 6982
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 6983,
    "end": 6984
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 6984,
    "end": 6985
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 6986,
    "end": 6987
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 6992,
    "end": 6997
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 6998,
    "end": 7006
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 7007,
    "end": 7008
  },
  {
    "type": "Identifier",
    "value": "inferFromNestedConditional",
    "start": 7009,
    "end": 7035
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7035,
    "end": 7036
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7036,
    "end": 7041
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7041,
    "end": 7042
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7042,
    "end": 7043
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 7048,
    "end": 7053
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 7054,
    "end": 7060
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7060,
    "end": 7061
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 7062,
    "end": 7068
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 7069,
    "end": 7077
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 7078,
    "end": 7079
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 7080,
    "end": 7088
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7088,
    "end": 7089
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7090,
    "end": 7091
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 7093,
    "end": 7100
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 7101,
    "end": 7109
  },
  {
    "type": "Identifier",
    "value": "inferFromInlineObject",
    "start": 7110,
    "end": 7131
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 7131,
    "end": 7132
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 7132,
    "end": 7133
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 7133,
    "end": 7134
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7135,
    "end": 7136
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 7136,
    "end": 7137
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7137,
    "end": 7138
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7138,
    "end": 7143
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7143,
    "end": 7144
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 7145,
    "end": 7146
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 7147,
    "end": 7154
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 7155,
    "end": 7162
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 7163,
    "end": 7164
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7165,
    "end": 7166
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7167,
    "end": 7172
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7172,
    "end": 7173
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7174,
    "end": 7175
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7176,
    "end": 7177
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7178,
    "end": 7179
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 7180,
    "end": 7185
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7185,
    "end": 7186
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7186,
    "end": 7187
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7188,
    "end": 7189
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7189,
    "end": 7190
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 7191,
    "end": 7199
  },
  {
    "type": "Identifier",
    "value": "f102",
    "start": 7200,
    "end": 7204
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 7204,
    "end": 7205
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7205,
    "end": 7206
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 7206,
    "end": 7207
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7207,
    "end": 7208
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7208,
    "end": 7213
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7213,
    "end": 7214
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7215,
    "end": 7216
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 7217,
    "end": 7224
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 7225,
    "end": 7232
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 7233,
    "end": 7234
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7235,
    "end": 7236
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7237,
    "end": 7242
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7242,
    "end": 7243
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7244,
    "end": 7245
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7246,
    "end": 7247
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7248,
    "end": 7249
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 7250,
    "end": 7255
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 7255,
    "end": 7256
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 7257,
    "end": 7265
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7265,
    "end": 7266
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7267,
    "end": 7268
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7268,
    "end": 7269
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7270,
    "end": 7271
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 7276,
    "end": 7281
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 7282,
    "end": 7290
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 7291,
    "end": 7292
  },
  {
    "type": "Identifier",
    "value": "inferFromInlineObject",
    "start": 7293,
    "end": 7314
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7314,
    "end": 7315
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7315,
    "end": 7320
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7320,
    "end": 7321
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7321,
    "end": 7322
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 7327,
    "end": 7332
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 7333,
    "end": 7339
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7339,
    "end": 7340
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 7341,
    "end": 7347
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 7348,
    "end": 7356
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 7357,
    "end": 7358
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 7359,
    "end": 7367
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7367,
    "end": 7368
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7369,
    "end": 7370
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 7372,
    "end": 7379
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 7380,
    "end": 7388
  },
  {
    "type": "Identifier",
    "value": "inferFromInlineFunction",
    "start": 7389,
    "end": 7412
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 7412,
    "end": 7413
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 7413,
    "end": 7414
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 7414,
    "end": 7415
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7416,
    "end": 7417
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 7417,
    "end": 7418
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7418,
    "end": 7419
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7419,
    "end": 7424
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7424,
    "end": 7425
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 7426,
    "end": 7427
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 7428,
    "end": 7435
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 7436,
    "end": 7443
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 7444,
    "end": 7445
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7446,
    "end": 7447
  },
  {
    "type": "Identifier",
    "value": "arg",
    "start": 7447,
    "end": 7450
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7450,
    "end": 7451
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7452,
    "end": 7453
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7453,
    "end": 7454
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 7455,
    "end": 7457
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7458,
    "end": 7459
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7460,
    "end": 7461
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 7462,
    "end": 7467
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7467,
    "end": 7468
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7468,
    "end": 7469
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7470,
    "end": 7471
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7471,
    "end": 7472
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 7473,
    "end": 7481
  },
  {
    "type": "Identifier",
    "value": "f103",
    "start": 7482,
    "end": 7486
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 7486,
    "end": 7487
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7487,
    "end": 7488
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 7488,
    "end": 7489
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7489,
    "end": 7490
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7490,
    "end": 7495
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7495,
    "end": 7496
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7497,
    "end": 7498
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 7499,
    "end": 7506
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 7507,
    "end": 7514
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 7515,
    "end": 7516
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7517,
    "end": 7518
  },
  {
    "type": "Identifier",
    "value": "arg",
    "start": 7518,
    "end": 7521
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7521,
    "end": 7522
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7523,
    "end": 7524
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7524,
    "end": 7525
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 7526,
    "end": 7528
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7529,
    "end": 7530
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7531,
    "end": 7532
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 7533,
    "end": 7538
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 7538,
    "end": 7539
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 7540,
    "end": 7548
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7548,
    "end": 7549
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7550,
    "end": 7551
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7551,
    "end": 7552
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7553,
    "end": 7554
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 7559,
    "end": 7564
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 7565,
    "end": 7573
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 7574,
    "end": 7575
  },
  {
    "type": "Identifier",
    "value": "inferFromInlineFunction",
    "start": 7576,
    "end": 7599
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7599,
    "end": 7600
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7600,
    "end": 7605
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7605,
    "end": 7606
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7606,
    "end": 7607
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 7612,
    "end": 7617
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 7618,
    "end": 7624
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7624,
    "end": 7625
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 7626,
    "end": 7632
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 7633,
    "end": 7641
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 7642,
    "end": 7643
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 7644,
    "end": 7652
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7652,
    "end": 7653
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7654,
    "end": 7655
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 7657,
    "end": 7664
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 7665,
    "end": 7673
  },
  {
    "type": "Identifier",
    "value": "inferFromInlineIntersection",
    "start": 7674,
    "end": 7701
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 7701,
    "end": 7702
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 7702,
    "end": 7703
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 7703,
    "end": 7704
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7705,
    "end": 7706
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 7706,
    "end": 7707
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7707,
    "end": 7708
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7708,
    "end": 7713
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7713,
    "end": 7714
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 7715,
    "end": 7716
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 7717,
    "end": 7724
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 7725,
    "end": 7732
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 7733,
    "end": 7734
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7735,
    "end": 7736
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 7737,
    "end": 7738
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7738,
    "end": 7739
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7740,
    "end": 7741
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7742,
    "end": 7743
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 7744,
    "end": 7745
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7746,
    "end": 7747
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 7748,
    "end": 7749
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7749,
    "end": 7750
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7751,
    "end": 7752
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7753,
    "end": 7754
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7755,
    "end": 7756
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 7757,
    "end": 7762
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7762,
    "end": 7763
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7763,
    "end": 7764
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 7765,
    "end": 7766
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7766,
    "end": 7767
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 7768,
    "end": 7776
  },
  {
    "type": "Identifier",
    "value": "f104",
    "start": 7777,
    "end": 7781
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 7781,
    "end": 7782
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7782,
    "end": 7783
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 7783,
    "end": 7784
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7784,
    "end": 7785
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7785,
    "end": 7790
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7790,
    "end": 7791
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7792,
    "end": 7793
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 7794,
    "end": 7801
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 7802,
    "end": 7809
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 7810,
    "end": 7811
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7812,
    "end": 7813
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 7814,
    "end": 7815
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7815,
    "end": 7816
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7817,
    "end": 7818
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7819,
    "end": 7820
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 7821,
    "end": 7822
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7823,
    "end": 7824
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 7825,
    "end": 7826
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7826,
    "end": 7827
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7828,
    "end": 7829
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7830,
    "end": 7831
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7832,
    "end": 7833
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 7834,
    "end": 7839
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 7839,
    "end": 7840
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 7841,
    "end": 7849
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7849,
    "end": 7850
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 7851,
    "end": 7852
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7852,
    "end": 7853
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7854,
    "end": 7855
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 7860,
    "end": 7865
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 7866,
    "end": 7874
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 7875,
    "end": 7876
  },
  {
    "type": "Identifier",
    "value": "inferFromInlineIntersection",
    "start": 7877,
    "end": 7904
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 7904,
    "end": 7905
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 7905,
    "end": 7910
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 7910,
    "end": 7911
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7911,
    "end": 7912
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 7917,
    "end": 7922
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 7923,
    "end": 7929
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 7929,
    "end": 7930
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 7931,
    "end": 7937
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 7938,
    "end": 7946
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 7947,
    "end": 7948
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 7949,
    "end": 7957
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 7957,
    "end": 7958
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 7959,
    "end": 7960
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 7962,
    "end": 7969
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 7970,
    "end": 7978
  },
  {
    "type": "Identifier",
    "value": "inferFromInlineMapped",
    "start": 7979,
    "end": 8000
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 8000,
    "end": 8001
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 8001,
    "end": 8002
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 8002,
    "end": 8003
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8004,
    "end": 8005
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8006,
    "end": 8013
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 8014,
    "end": 8020
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 8020,
    "end": 8021
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8021,
    "end": 8022
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8022,
    "end": 8027
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8027,
    "end": 8028
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 8029,
    "end": 8030
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8031,
    "end": 8038
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 8039,
    "end": 8046
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8047,
    "end": 8048
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8049,
    "end": 8050
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 8051,
    "end": 8052
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 8052,
    "end": 8053
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 8054,
    "end": 8056
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 8057,
    "end": 8062
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8063,
    "end": 8064
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 8064,
    "end": 8065
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8065,
    "end": 8066
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8067,
    "end": 8068
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 8068,
    "end": 8069
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 8069,
    "end": 8070
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 8070,
    "end": 8071
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 8072,
    "end": 8073
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8074,
    "end": 8075
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8076,
    "end": 8081
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8081,
    "end": 8082
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8082,
    "end": 8083
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8084,
    "end": 8085
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 8085,
    "end": 8086
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 8087,
    "end": 8095
  },
  {
    "type": "Identifier",
    "value": "f105",
    "start": 8096,
    "end": 8100
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 8100,
    "end": 8101
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8101,
    "end": 8102
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8103,
    "end": 8110
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 8111,
    "end": 8117
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 8117,
    "end": 8118
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8118,
    "end": 8119
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8119,
    "end": 8124
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8124,
    "end": 8125
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8126,
    "end": 8127
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8128,
    "end": 8135
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 8136,
    "end": 8143
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8144,
    "end": 8145
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8146,
    "end": 8147
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 8148,
    "end": 8149
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 8149,
    "end": 8150
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 8151,
    "end": 8153
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 8154,
    "end": 8159
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8160,
    "end": 8161
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 8161,
    "end": 8162
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8162,
    "end": 8163
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8164,
    "end": 8165
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 8165,
    "end": 8166
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 8166,
    "end": 8167
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 8167,
    "end": 8168
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 8169,
    "end": 8170
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8171,
    "end": 8172
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8173,
    "end": 8178
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 8178,
    "end": 8179
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 8180,
    "end": 8188
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8188,
    "end": 8189
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8190,
    "end": 8191
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8191,
    "end": 8192
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8193,
    "end": 8194
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 8199,
    "end": 8204
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 8205,
    "end": 8213
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 8214,
    "end": 8215
  },
  {
    "type": "Identifier",
    "value": "inferFromInlineMapped",
    "start": 8216,
    "end": 8237
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8237,
    "end": 8238
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8238,
    "end": 8243
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8243,
    "end": 8244
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 8244,
    "end": 8245
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 8250,
    "end": 8255
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 8256,
    "end": 8262
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8262,
    "end": 8263
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 8264,
    "end": 8270
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 8271,
    "end": 8279
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 8280,
    "end": 8281
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 8282,
    "end": 8290
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 8290,
    "end": 8291
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 8292,
    "end": 8293
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 8295,
    "end": 8302
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 8303,
    "end": 8311
  },
  {
    "type": "Identifier",
    "value": "inferFromNestedNonDistributiveConditional",
    "start": 8312,
    "end": 8353
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 8353,
    "end": 8354
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 8354,
    "end": 8355
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 8355,
    "end": 8356
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8357,
    "end": 8358
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 8358,
    "end": 8359
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8359,
    "end": 8360
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8360,
    "end": 8365
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8365,
    "end": 8366
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 8367,
    "end": 8368
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8369,
    "end": 8376
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 8377,
    "end": 8384
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8385,
    "end": 8386
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8387,
    "end": 8388
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 8388,
    "end": 8389
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 8389,
    "end": 8390
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 8390,
    "end": 8391
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8392,
    "end": 8399
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 8400,
    "end": 8401
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 8401,
    "end": 8407
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 8407,
    "end": 8408
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8409,
    "end": 8410
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8411,
    "end": 8412
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8413,
    "end": 8418
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8418,
    "end": 8419
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8420,
    "end": 8421
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 8422,
    "end": 8423
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8424,
    "end": 8425
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8426,
    "end": 8431
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8431,
    "end": 8432
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8433,
    "end": 8434
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8435,
    "end": 8440
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8440,
    "end": 8441
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8441,
    "end": 8442
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8443,
    "end": 8444
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 8444,
    "end": 8445
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 8446,
    "end": 8454
  },
  {
    "type": "Identifier",
    "value": "f106",
    "start": 8455,
    "end": 8459
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 8459,
    "end": 8460
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8460,
    "end": 8461
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 8461,
    "end": 8462
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8462,
    "end": 8463
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8463,
    "end": 8468
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8468,
    "end": 8469
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8470,
    "end": 8471
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8472,
    "end": 8479
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 8480,
    "end": 8487
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8488,
    "end": 8489
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8490,
    "end": 8491
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 8491,
    "end": 8492
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8492,
    "end": 8493
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 8493,
    "end": 8494
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8495,
    "end": 8502
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 8503,
    "end": 8504
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 8504,
    "end": 8510
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 8510,
    "end": 8511
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8512,
    "end": 8513
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8514,
    "end": 8515
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8516,
    "end": 8521
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8521,
    "end": 8522
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8523,
    "end": 8524
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 8525,
    "end": 8526
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8527,
    "end": 8528
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8529,
    "end": 8534
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8534,
    "end": 8535
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8536,
    "end": 8537
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8538,
    "end": 8543
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 8543,
    "end": 8544
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 8545,
    "end": 8553
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8553,
    "end": 8554
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8555,
    "end": 8556
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8556,
    "end": 8557
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8558,
    "end": 8559
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 8564,
    "end": 8569
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 8570,
    "end": 8578
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 8579,
    "end": 8580
  },
  {
    "type": "Identifier",
    "value": "inferFromNestedNonDistributiveConditional",
    "start": 8581,
    "end": 8622
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8622,
    "end": 8623
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8623,
    "end": 8628
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8628,
    "end": 8629
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 8629,
    "end": 8630
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 8635,
    "end": 8640
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 8641,
    "end": 8647
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8647,
    "end": 8648
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 8649,
    "end": 8655
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 8656,
    "end": 8664
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 8665,
    "end": 8666
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 8667,
    "end": 8675
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 8675,
    "end": 8676
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 8677,
    "end": 8678
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 8680,
    "end": 8687
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 8688,
    "end": 8696
  },
  {
    "type": "Identifier",
    "value": "inferFromNestedDistributiveConditional",
    "start": 8697,
    "end": 8735
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 8735,
    "end": 8736
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 8736,
    "end": 8737
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 8737,
    "end": 8738
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8739,
    "end": 8740
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 8740,
    "end": 8741
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8741,
    "end": 8742
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8742,
    "end": 8747
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8747,
    "end": 8748
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 8749,
    "end": 8750
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8751,
    "end": 8758
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 8759,
    "end": 8766
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8767,
    "end": 8768
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8769,
    "end": 8770
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 8770,
    "end": 8771
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8772,
    "end": 8779
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 8780,
    "end": 8786
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8787,
    "end": 8788
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8789,
    "end": 8790
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8791,
    "end": 8796
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8796,
    "end": 8797
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8798,
    "end": 8799
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 8800,
    "end": 8801
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8802,
    "end": 8803
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8804,
    "end": 8809
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8809,
    "end": 8810
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8811,
    "end": 8812
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8813,
    "end": 8818
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8818,
    "end": 8819
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8819,
    "end": 8820
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 8821,
    "end": 8822
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 8822,
    "end": 8823
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 8824,
    "end": 8832
  },
  {
    "type": "Identifier",
    "value": "f107",
    "start": 8833,
    "end": 8837
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 8837,
    "end": 8838
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8838,
    "end": 8839
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 8839,
    "end": 8840
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8840,
    "end": 8841
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8841,
    "end": 8846
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8846,
    "end": 8847
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8848,
    "end": 8849
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8850,
    "end": 8857
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 8858,
    "end": 8865
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8866,
    "end": 8867
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8868,
    "end": 8869
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8869,
    "end": 8870
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 8871,
    "end": 8878
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 8879,
    "end": 8885
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 8886,
    "end": 8887
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8888,
    "end": 8889
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8890,
    "end": 8895
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8895,
    "end": 8896
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8897,
    "end": 8898
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 8899,
    "end": 8900
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8901,
    "end": 8902
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8903,
    "end": 8908
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8908,
    "end": 8909
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8910,
    "end": 8911
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 8912,
    "end": 8917
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 8917,
    "end": 8918
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 8919,
    "end": 8927
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 8927,
    "end": 8928
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 8929,
    "end": 8930
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8930,
    "end": 8931
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 8932,
    "end": 8933
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 8938,
    "end": 8943
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 8944,
    "end": 8952
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 8953,
    "end": 8954
  },
  {
    "type": "Identifier",
    "value": "inferFromNestedDistributiveConditional",
    "start": 8955,
    "end": 8993
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 8993,
    "end": 8994
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 8994,
    "end": 8999
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 8999,
    "end": 9000
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9000,
    "end": 9001
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 9006,
    "end": 9011
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 9012,
    "end": 9018
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9018,
    "end": 9019
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 9020,
    "end": 9026
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 9027,
    "end": 9035
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 9036,
    "end": 9037
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 9038,
    "end": 9046
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9046,
    "end": 9047
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9048,
    "end": 9049
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 9051,
    "end": 9058
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 9059,
    "end": 9067
  },
  {
    "type": "Identifier",
    "value": "inferFromFalseBranch",
    "start": 9068,
    "end": 9088
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 9088,
    "end": 9089
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 9089,
    "end": 9090
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 9090,
    "end": 9091
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9092,
    "end": 9093
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 9093,
    "end": 9094
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9094,
    "end": 9095
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9095,
    "end": 9100
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9100,
    "end": 9101
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 9102,
    "end": 9103
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 9104,
    "end": 9111
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 9112,
    "end": 9118
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 9119,
    "end": 9120
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 9121,
    "end": 9126
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9127,
    "end": 9128
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9129,
    "end": 9130
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9131,
    "end": 9136
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9136,
    "end": 9137
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9138,
    "end": 9139
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9140,
    "end": 9141
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9141,
    "end": 9142
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9142,
    "end": 9143
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9144,
    "end": 9145
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9145,
    "end": 9146
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 9147,
    "end": 9155
  },
  {
    "type": "Identifier",
    "value": "f108",
    "start": 9156,
    "end": 9160
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 9160,
    "end": 9161
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9161,
    "end": 9162
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 9162,
    "end": 9163
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9163,
    "end": 9164
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9164,
    "end": 9169
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9169,
    "end": 9170
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9171,
    "end": 9172
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 9173,
    "end": 9180
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 9181,
    "end": 9187
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 9188,
    "end": 9189
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 9190,
    "end": 9195
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9196,
    "end": 9197
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9198,
    "end": 9199
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9200,
    "end": 9205
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9205,
    "end": 9206
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9207,
    "end": 9208
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9209,
    "end": 9210
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 9210,
    "end": 9211
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 9212,
    "end": 9220
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9220,
    "end": 9221
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9222,
    "end": 9223
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9223,
    "end": 9224
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9225,
    "end": 9226
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 9231,
    "end": 9236
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 9237,
    "end": 9245
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 9246,
    "end": 9247
  },
  {
    "type": "Identifier",
    "value": "inferFromFalseBranch",
    "start": 9248,
    "end": 9268
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9268,
    "end": 9269
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9269,
    "end": 9274
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9274,
    "end": 9275
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9275,
    "end": 9276
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 9281,
    "end": 9286
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 9287,
    "end": 9293
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9293,
    "end": 9294
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 9295,
    "end": 9301
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 9302,
    "end": 9310
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 9311,
    "end": 9312
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 9313,
    "end": 9321
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9321,
    "end": 9322
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9323,
    "end": 9324
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 9326,
    "end": 9333
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 9334,
    "end": 9342
  },
  {
    "type": "Identifier",
    "value": "inferFromExtendsType",
    "start": 9343,
    "end": 9363
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 9363,
    "end": 9364
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 9364,
    "end": 9365
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 9365,
    "end": 9366
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9367,
    "end": 9368
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 9368,
    "end": 9369
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9369,
    "end": 9370
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9370,
    "end": 9375
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9375,
    "end": 9376
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 9377,
    "end": 9378
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 9379,
    "end": 9386
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9387,
    "end": 9388
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9389,
    "end": 9394
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9394,
    "end": 9395
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9396,
    "end": 9397
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9398,
    "end": 9399
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 9400,
    "end": 9401
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 9402,
    "end": 9403
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9404,
    "end": 9405
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 9406,
    "end": 9407
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9407,
    "end": 9408
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9408,
    "end": 9409
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9410,
    "end": 9411
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9411,
    "end": 9412
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 9413,
    "end": 9421
  },
  {
    "type": "Identifier",
    "value": "f109",
    "start": 9422,
    "end": 9426
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 9426,
    "end": 9427
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9427,
    "end": 9428
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 9428,
    "end": 9429
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9429,
    "end": 9430
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9430,
    "end": 9435
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9435,
    "end": 9436
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9437,
    "end": 9438
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 9439,
    "end": 9446
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9447,
    "end": 9448
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9449,
    "end": 9454
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9454,
    "end": 9455
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9456,
    "end": 9457
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9458,
    "end": 9459
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 9460,
    "end": 9461
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 9462,
    "end": 9463
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9464,
    "end": 9465
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 9466,
    "end": 9467
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 9467,
    "end": 9468
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 9469,
    "end": 9477
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9477,
    "end": 9478
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9479,
    "end": 9480
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9480,
    "end": 9481
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9482,
    "end": 9483
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 9488,
    "end": 9493
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 9494,
    "end": 9502
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 9503,
    "end": 9504
  },
  {
    "type": "Identifier",
    "value": "inferFromExtendsType",
    "start": 9505,
    "end": 9525
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9525,
    "end": 9526
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9526,
    "end": 9531
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9531,
    "end": 9532
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9532,
    "end": 9533
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 9538,
    "end": 9543
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 9544,
    "end": 9550
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9550,
    "end": 9551
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 9552,
    "end": 9558
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 9559,
    "end": 9567
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 9568,
    "end": 9569
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 9570,
    "end": 9578
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9578,
    "end": 9579
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9580,
    "end": 9581
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 9583,
    "end": 9590
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 9591,
    "end": 9599
  },
  {
    "type": "Identifier",
    "value": "inferFromPlainTarget",
    "start": 9600,
    "end": 9620
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 9620,
    "end": 9621
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9621,
    "end": 9622
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 9622,
    "end": 9623
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9623,
    "end": 9624
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9624,
    "end": 9629
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9629,
    "end": 9630
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9631,
    "end": 9632
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9633,
    "end": 9638
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9638,
    "end": 9639
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9640,
    "end": 9641
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9642,
    "end": 9643
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9643,
    "end": 9644
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9644,
    "end": 9645
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9646,
    "end": 9647
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9647,
    "end": 9648
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 9649,
    "end": 9657
  },
  {
    "type": "Identifier",
    "value": "f110",
    "start": 9658,
    "end": 9662
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 9662,
    "end": 9663
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9663,
    "end": 9664
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 9664,
    "end": 9665
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9665,
    "end": 9666
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9666,
    "end": 9671
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9671,
    "end": 9672
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9673,
    "end": 9674
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 9675,
    "end": 9682
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 9683,
    "end": 9690
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 9691,
    "end": 9692
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9693,
    "end": 9694
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9695,
    "end": 9700
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9700,
    "end": 9701
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9702,
    "end": 9703
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9704,
    "end": 9705
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9706,
    "end": 9707
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 9708,
    "end": 9713
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 9713,
    "end": 9714
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 9715,
    "end": 9723
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9723,
    "end": 9724
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9725,
    "end": 9726
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9726,
    "end": 9727
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9728,
    "end": 9729
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 9734,
    "end": 9739
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 9740,
    "end": 9748
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 9749,
    "end": 9750
  },
  {
    "type": "Identifier",
    "value": "inferFromPlainTarget",
    "start": 9751,
    "end": 9771
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9771,
    "end": 9772
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9772,
    "end": 9777
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9777,
    "end": 9778
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9778,
    "end": 9779
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 9784,
    "end": 9789
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 9790,
    "end": 9796
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9796,
    "end": 9797
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 9798,
    "end": 9804
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 9805,
    "end": 9813
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 9814,
    "end": 9815
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 9816,
    "end": 9824
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9824,
    "end": 9825
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9826,
    "end": 9827
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 9829,
    "end": 9836
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 9837,
    "end": 9845
  },
  {
    "type": "Identifier",
    "value": "inferFromWrappedConditional",
    "start": 9846,
    "end": 9873
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 9873,
    "end": 9874
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 9874,
    "end": 9875
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 9875,
    "end": 9876
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9877,
    "end": 9878
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 9878,
    "end": 9879
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9879,
    "end": 9880
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9880,
    "end": 9885
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9885,
    "end": 9886
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9887,
    "end": 9888
  },
  {
    "type": "Identifier",
    "value": "wrap",
    "start": 9889,
    "end": 9893
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9893,
    "end": 9894
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 9895,
    "end": 9896
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 9897,
    "end": 9904
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 9905,
    "end": 9912
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 9913,
    "end": 9914
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9915,
    "end": 9916
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9917,
    "end": 9922
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9922,
    "end": 9923
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9924,
    "end": 9925
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9926,
    "end": 9927
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9928,
    "end": 9929
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 9930,
    "end": 9935
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 9936,
    "end": 9937
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 9937,
    "end": 9938
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9938,
    "end": 9939
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 9940,
    "end": 9941
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 9941,
    "end": 9942
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 9943,
    "end": 9951
  },
  {
    "type": "Identifier",
    "value": "f111",
    "start": 9952,
    "end": 9956
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 9956,
    "end": 9957
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9957,
    "end": 9958
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 9958,
    "end": 9959
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 9959,
    "end": 9960
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9960,
    "end": 9965
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9965,
    "end": 9966
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9967,
    "end": 9968
  },
  {
    "type": "Identifier",
    "value": "wrap",
    "start": 9969,
    "end": 9973
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 9973,
    "end": 9974
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 9975,
    "end": 9976
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 9977,
    "end": 9984
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 9985,
    "end": 9992
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 9993,
    "end": 9994
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9995,
    "end": 9996
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 9997,
    "end": 10002
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10002,
    "end": 10003
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10004,
    "end": 10005
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10006,
    "end": 10007
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10008,
    "end": 10009
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 10010,
    "end": 10015
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10016,
    "end": 10017
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 10017,
    "end": 10018
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 10019,
    "end": 10027
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10027,
    "end": 10028
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10029,
    "end": 10030
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10030,
    "end": 10031
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10032,
    "end": 10033
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 10038,
    "end": 10043
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 10044,
    "end": 10052
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 10053,
    "end": 10054
  },
  {
    "type": "Identifier",
    "value": "inferFromWrappedConditional",
    "start": 10055,
    "end": 10082
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10082,
    "end": 10083
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 10083,
    "end": 10088
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10088,
    "end": 10089
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 10089,
    "end": 10090
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 10095,
    "end": 10100
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 10101,
    "end": 10107
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10107,
    "end": 10108
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 10109,
    "end": 10115
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 10116,
    "end": 10124
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 10125,
    "end": 10126
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 10127,
    "end": 10135
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 10135,
    "end": 10136
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10137,
    "end": 10138
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 10140,
    "end": 10147
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 10148,
    "end": 10156
  },
  {
    "type": "Identifier",
    "value": "inferFromCallbackParameter",
    "start": 10157,
    "end": 10183
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 10183,
    "end": 10184
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 10184,
    "end": 10185
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 10185,
    "end": 10186
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 10187,
    "end": 10188
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 10188,
    "end": 10189
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10189,
    "end": 10190
  },
  {
    "type": "Identifier",
    "value": "cb",
    "start": 10190,
    "end": 10192
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10192,
    "end": 10193
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10194,
    "end": 10195
  },
  {
    "type": "Identifier",
    "value": "arg",
    "start": 10195,
    "end": 10198
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10198,
    "end": 10199
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 10200,
    "end": 10201
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 10202,
    "end": 10209
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 10210,
    "end": 10217
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 10218,
    "end": 10219
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10220,
    "end": 10221
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 10222,
    "end": 10227
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10227,
    "end": 10228
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 10229,
    "end": 10230
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10231,
    "end": 10232
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10233,
    "end": 10234
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 10235,
    "end": 10240
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10240,
    "end": 10241
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 10242,
    "end": 10244
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 10245,
    "end": 10249
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10249,
    "end": 10250
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10250,
    "end": 10251
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 10252,
    "end": 10253
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 10253,
    "end": 10254
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 10255,
    "end": 10263
  },
  {
    "type": "Identifier",
    "value": "f112",
    "start": 10264,
    "end": 10268
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 10268,
    "end": 10269
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10269,
    "end": 10270
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 10270,
    "end": 10271
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10271,
    "end": 10272
  },
  {
    "type": "Identifier",
    "value": "cb",
    "start": 10272,
    "end": 10274
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10274,
    "end": 10275
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10276,
    "end": 10277
  },
  {
    "type": "Identifier",
    "value": "arg",
    "start": 10277,
    "end": 10280
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10280,
    "end": 10281
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10282,
    "end": 10283
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 10284,
    "end": 10291
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 10292,
    "end": 10299
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 10300,
    "end": 10301
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10302,
    "end": 10303
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 10304,
    "end": 10309
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10309,
    "end": 10310
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10311,
    "end": 10312
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10313,
    "end": 10314
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10315,
    "end": 10316
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 10317,
    "end": 10322
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10322,
    "end": 10323
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 10324,
    "end": 10326
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 10327,
    "end": 10331
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 10331,
    "end": 10332
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 10333,
    "end": 10341
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10341,
    "end": 10342
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10343,
    "end": 10344
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10344,
    "end": 10345
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10346,
    "end": 10347
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 10352,
    "end": 10357
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 10358,
    "end": 10366
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 10367,
    "end": 10368
  },
  {
    "type": "Identifier",
    "value": "inferFromCallbackParameter",
    "start": 10369,
    "end": 10395
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10395,
    "end": 10396
  },
  {
    "type": "Identifier",
    "value": "cb",
    "start": 10396,
    "end": 10398
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10398,
    "end": 10399
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 10399,
    "end": 10400
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 10405,
    "end": 10410
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 10411,
    "end": 10417
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10417,
    "end": 10418
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 10419,
    "end": 10425
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 10426,
    "end": 10434
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 10435,
    "end": 10436
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 10437,
    "end": 10445
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 10445,
    "end": 10446
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10447,
    "end": 10448
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 10450,
    "end": 10457
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 10458,
    "end": 10466
  },
  {
    "type": "Identifier",
    "value": "inferFromDeeplyNested",
    "start": 10467,
    "end": 10488
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 10488,
    "end": 10489
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 10489,
    "end": 10490
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 10490,
    "end": 10491
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 10492,
    "end": 10493
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 10493,
    "end": 10494
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10494,
    "end": 10495
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 10495,
    "end": 10500
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10500,
    "end": 10501
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 10502,
    "end": 10503
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 10504,
    "end": 10511
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 10512,
    "end": 10519
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 10520,
    "end": 10521
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10522,
    "end": 10523
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 10524,
    "end": 10525
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10525,
    "end": 10526
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10527,
    "end": 10528
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 10529,
    "end": 10530
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10530,
    "end": 10531
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 10532,
    "end": 10533
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10533,
    "end": 10534
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10534,
    "end": 10535
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 10536,
    "end": 10538
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 10539,
    "end": 10540
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 10540,
    "end": 10541
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10542,
    "end": 10543
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10544,
    "end": 10545
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10546,
    "end": 10547
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 10548,
    "end": 10553
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10553,
    "end": 10554
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10554,
    "end": 10555
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 10556,
    "end": 10557
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 10557,
    "end": 10558
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 10559,
    "end": 10567
  },
  {
    "type": "Identifier",
    "value": "f113",
    "start": 10568,
    "end": 10572
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 10572,
    "end": 10573
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10573,
    "end": 10574
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 10574,
    "end": 10575
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10575,
    "end": 10576
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 10576,
    "end": 10581
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10581,
    "end": 10582
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10583,
    "end": 10584
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 10585,
    "end": 10592
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 10593,
    "end": 10600
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 10601,
    "end": 10602
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10603,
    "end": 10604
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 10605,
    "end": 10606
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10606,
    "end": 10607
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10608,
    "end": 10609
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 10610,
    "end": 10611
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10611,
    "end": 10612
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 10613,
    "end": 10614
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10614,
    "end": 10615
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10615,
    "end": 10616
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 10617,
    "end": 10619
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10620,
    "end": 10621
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 10621,
    "end": 10622
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10623,
    "end": 10624
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10625,
    "end": 10626
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10627,
    "end": 10628
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 10629,
    "end": 10634
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 10634,
    "end": 10635
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 10636,
    "end": 10644
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10644,
    "end": 10645
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 10646,
    "end": 10647
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10647,
    "end": 10648
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10649,
    "end": 10650
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 10655,
    "end": 10660
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 10661,
    "end": 10669
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 10670,
    "end": 10671
  },
  {
    "type": "Identifier",
    "value": "inferFromDeeplyNested",
    "start": 10672,
    "end": 10693
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 10693,
    "end": 10694
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 10694,
    "end": 10699
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 10699,
    "end": 10700
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 10700,
    "end": 10701
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 10706,
    "end": 10711
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 10712,
    "end": 10718
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 10718,
    "end": 10719
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 10720,
    "end": 10726
  },
  {
    "type": "Identifier",
    "value": "inferred",
    "start": 10727,
    "end": 10735
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 10736,
    "end": 10737
  },
  {
    "type": "Identifier",
    "value": "ordinary",
    "start": 10738,
    "end": 10746
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 10746,
    "end": 10747
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 10748,
    "end": 10749
  }
]
```
