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
        "name": "SharedUnionFieldsDeep1",
        "optional": false,
        "typeAnnotation": null,
        "start": 5,
        "end": 27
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
              "start": 28,
              "end": 29
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 28,
            "end": 29
          }
        ],
        "start": 27,
        "end": 30
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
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
                "start": 34,
                "end": 35
              },
              "typeArguments": null,
              "start": 34,
              "end": 35
            }
          ],
          "start": 33,
          "end": 36
        },
        "extendsType": {
          "type": "TSTupleType",
          "elementTypes": [
            {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSUnknownKeyword",
                "start": 46,
                "end": 53
              },
              "start": 46,
              "end": 55
            }
          ],
          "start": 45,
          "end": 56
        },
        "trueType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 123,
              "end": 124
            },
            "start": 123,
            "end": 124
          },
          "extendsType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 133,
                "end": 134
              },
              "typeArguments": null,
              "start": 133,
              "end": 134
            },
            "indexType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "length",
                "raw": "\"length\"",
                "start": 135,
                "end": 143
              },
              "start": 135,
              "end": 143
            },
            "start": 133,
            "end": 144
          },
          "trueType": {
            "type": "TSTupleType",
            "elementTypes": [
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
                    "start": 152,
                    "end": 153
                  },
                  "typeArguments": null,
                  "start": 152,
                  "end": 153
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": 0,
                    "raw": "0",
                    "start": 154,
                    "end": 155
                  },
                  "start": 154,
                  "end": 155
                },
                "start": 152,
                "end": 156
              }
            ],
            "start": 151,
            "end": 157
          },
          "falseType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 164,
              "end": 165
            },
            "typeArguments": null,
            "start": 164,
            "end": 165
          },
          "start": 123,
          "end": 165
        },
        "falseType": {
          "type": "TSConditionalType",
          "checkType": {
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
                "start": 176,
                "end": 177
              },
              "typeArguments": null,
              "start": 176,
              "end": 177
            },
            "start": 170,
            "end": 177
          },
          "extendsType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "CommonKeys",
                "optional": false,
                "typeAnnotation": null,
                "start": 192,
                "end": 202
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 192,
              "end": 202
            },
            "start": 186,
            "end": 202
          },
          "trueType": {
            "type": "TSConditionalType",
            "checkType": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "CommonKeys",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 209,
                      "end": 219
                    },
                    "typeArguments": null,
                    "start": 209,
                    "end": 219
                  }
                ],
                "start": 208,
                "end": 220
              },
              "extendsType": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSNeverKeyword",
                    "start": 230,
                    "end": 235
                  }
                ],
                "start": 229,
                "end": 236
              },
              "trueType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 239,
                  "end": 243
                },
                "start": 239,
                "end": 243
              },
              "falseType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": false,
                  "raw": "false",
                  "start": 246,
                  "end": 251
                },
                "start": 246,
                "end": 251
              },
              "start": 208,
              "end": 251
            },
            "extendsType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": false,
                "raw": "false",
                "start": 261,
                "end": 266
              },
              "start": 261,
              "end": 266
            },
            "trueType": {
              "type": "TSMappedType",
              "key": {
                "type": "Identifier",
                "decorators": [],
                "name": "Key",
                "optional": false,
                "typeAnnotation": null,
                "start": 284,
                "end": 287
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
                    "start": 297,
                    "end": 298
                  },
                  "typeArguments": null,
                  "start": 297,
                  "end": 298
                },
                "start": 291,
                "end": 298
              },
              "nameType": null,
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SharedUnionFieldsDeep1",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 301,
                  "end": 323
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
                          "start": 324,
                          "end": 325
                        },
                        "typeArguments": null,
                        "start": 324,
                        "end": 325
                      },
                      "indexType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Key",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 326,
                          "end": 329
                        },
                        "typeArguments": null,
                        "start": 326,
                        "end": 329
                      },
                      "start": 324,
                      "end": 330
                    }
                  ],
                  "start": 323,
                  "end": 331
                },
                "start": 301,
                "end": 331
              },
              "optional": false,
              "readonly": null,
              "start": 273,
              "end": 340
            },
            "falseType": {
              "type": "TSTypeLiteral",
              "members": [],
              "start": 347,
              "end": 349
            },
            "start": 207,
            "end": 349
          },
          "falseType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 354,
              "end": 355
            },
            "typeArguments": null,
            "start": 354,
            "end": 355
          },
          "start": 170,
          "end": 355
        },
        "start": 33,
        "end": 355
      },
      "declare": false,
      "start": 0,
      "end": 356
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
            "name": "actual1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SharedUnionFieldsDeep1",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 396,
                  "end": 418
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSUnionType",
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
                                "name": "tuple",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 424,
                                "end": 429
                              },
                              "typeAnnotation": {
                                "type": "TSTypeAnnotation",
                                "typeAnnotation": {
                                  "type": "TSTupleType",
                                  "elementTypes": [
                                    {
                                      "type": "TSNumberKeyword",
                                      "start": 432,
                                      "end": 438
                                    }
                                  ],
                                  "start": 431,
                                  "end": 439
                                },
                                "start": 429,
                                "end": 439
                              },
                              "accessibility": null,
                              "static": false,
                              "start": 424,
                              "end": 439
                            }
                          ],
                          "start": 422,
                          "end": 441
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
                                "name": "tuple",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 446,
                                "end": 451
                              },
                              "typeAnnotation": {
                                "type": "TSTypeAnnotation",
                                "typeAnnotation": {
                                  "type": "TSTupleType",
                                  "elementTypes": [
                                    {
                                      "type": "TSNumberKeyword",
                                      "start": 454,
                                      "end": 460
                                    },
                                    {
                                      "type": "TSStringKeyword",
                                      "start": 462,
                                      "end": 468
                                    }
                                  ],
                                  "start": 453,
                                  "end": 469
                                },
                                "start": 451,
                                "end": 469
                              },
                              "accessibility": null,
                              "static": false,
                              "start": 446,
                              "end": 469
                            }
                          ],
                          "start": 444,
                          "end": 471
                        }
                      ],
                      "start": 422,
                      "end": 471
                    }
                  ],
                  "start": 418,
                  "end": 473
                },
                "start": 396,
                "end": 473
              },
              "start": 394,
              "end": 473
            },
            "start": 387,
            "end": 473
          },
          "init": null,
          "definite": false,
          "start": 387,
          "end": 473
        }
      ],
      "declare": true,
      "start": 373,
      "end": 474
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SharedUnionFieldsDeep2",
        "optional": false,
        "typeAnnotation": null,
        "start": 481,
        "end": 503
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
              "start": 504,
              "end": 505
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 504,
            "end": 505
          }
        ],
        "start": 503,
        "end": 506
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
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
                "start": 510,
                "end": 511
              },
              "typeArguments": null,
              "start": 510,
              "end": 511
            }
          ],
          "start": 509,
          "end": 512
        },
        "extendsType": {
          "type": "TSTupleType",
          "elementTypes": [
            {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSUnknownKeyword",
                "start": 522,
                "end": 529
              },
              "start": 522,
              "end": 531
            }
          ],
          "start": 521,
          "end": 532
        },
        "trueType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 599,
              "end": 600
            },
            "start": 599,
            "end": 600
          },
          "extendsType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 609,
                "end": 610
              },
              "typeArguments": null,
              "start": 609,
              "end": 610
            },
            "indexType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "length",
                "raw": "\"length\"",
                "start": 611,
                "end": 619
              },
              "start": 611,
              "end": 619
            },
            "start": 609,
            "end": 620
          },
          "trueType": {
            "type": "TSTupleType",
            "elementTypes": [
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
                    "start": 628,
                    "end": 629
                  },
                  "typeArguments": null,
                  "start": 628,
                  "end": 629
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": 0,
                    "raw": "0",
                    "start": 630,
                    "end": 631
                  },
                  "start": 630,
                  "end": 631
                },
                "start": 628,
                "end": 632
              }
            ],
            "start": 627,
            "end": 633
          },
          "falseType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 640,
              "end": 641
            },
            "typeArguments": null,
            "start": 640,
            "end": 641
          },
          "start": 599,
          "end": 641
        },
        "falseType": {
          "type": "TSConditionalType",
          "checkType": {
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
                "start": 652,
                "end": 653
              },
              "typeArguments": null,
              "start": 652,
              "end": 653
            },
            "start": 646,
            "end": 653
          },
          "extendsType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "CommonKeys",
                "optional": false,
                "typeAnnotation": null,
                "start": 668,
                "end": 678
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 668,
              "end": 678
            },
            "start": 662,
            "end": 678
          },
          "trueType": {
            "type": "TSConditionalType",
            "checkType": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "CommonKeys",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 685,
                      "end": 695
                    },
                    "typeArguments": null,
                    "start": 685,
                    "end": 695
                  }
                ],
                "start": 684,
                "end": 696
              },
              "extendsType": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSNeverKeyword",
                    "start": 706,
                    "end": 711
                  }
                ],
                "start": 705,
                "end": 712
              },
              "trueType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 715,
                  "end": 719
                },
                "start": 715,
                "end": 719
              },
              "falseType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": false,
                  "raw": "false",
                  "start": 722,
                  "end": 727
                },
                "start": 722,
                "end": 727
              },
              "start": 684,
              "end": 727
            },
            "extendsType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": false,
                "raw": "false",
                "start": 737,
                "end": 742
              },
              "start": 737,
              "end": 742
            },
            "trueType": {
              "type": "TSConditionalType",
              "checkType": {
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
                    "start": 755,
                    "end": 756
                  },
                  "typeArguments": null,
                  "start": 755,
                  "end": 756
                },
                "start": 749,
                "end": 756
              },
              "extendsType": {
                "type": "TSInferType",
                "typeParameter": {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Keys",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 771,
                    "end": 775
                  },
                  "constraint": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "PropertyKey",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 784,
                      "end": 795
                    },
                    "typeArguments": null,
                    "start": 784,
                    "end": 795
                  },
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 771,
                  "end": 795
                },
                "start": 765,
                "end": 795
              },
              "trueType": {
                "type": "TSMappedType",
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Key",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 817,
                  "end": 820
                },
                "constraint": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Keys",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 824,
                    "end": 828
                  },
                  "typeArguments": null,
                  "start": 824,
                  "end": 828
                },
                "nameType": null,
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "SharedUnionFieldsDeep2",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 831,
                    "end": 853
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
                            "start": 854,
                            "end": 855
                          },
                          "typeArguments": null,
                          "start": 854,
                          "end": 855
                        },
                        "indexType": {
                          "type": "TSIntersectionType",
                          "types": [
                            {
                              "type": "TSTypeReference",
                              "typeName": {
                                "type": "Identifier",
                                "decorators": [],
                                "name": "Key",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 856,
                                "end": 859
                              },
                              "typeArguments": null,
                              "start": 856,
                              "end": 859
                            },
                            {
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
                                  "start": 868,
                                  "end": 869
                                },
                                "typeArguments": null,
                                "start": 868,
                                "end": 869
                              },
                              "start": 862,
                              "end": 869
                            }
                          ],
                          "start": 856,
                          "end": 869
                        },
                        "start": 854,
                        "end": 870
                      }
                    ],
                    "start": 853,
                    "end": 871
                  },
                  "start": 831,
                  "end": 871
                },
                "optional": false,
                "readonly": null,
                "start": 804,
                "end": 882
              },
              "falseType": {
                "type": "TSNeverKeyword",
                "start": 891,
                "end": 896
              },
              "start": 749,
              "end": 896
            },
            "falseType": {
              "type": "TSTypeLiteral",
              "members": [],
              "start": 903,
              "end": 905
            },
            "start": 683,
            "end": 905
          },
          "falseType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 910,
              "end": 911
            },
            "typeArguments": null,
            "start": 910,
            "end": 911
          },
          "start": 646,
          "end": 911
        },
        "start": 509,
        "end": 911
      },
      "declare": false,
      "start": 476,
      "end": 912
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
            "name": "actual2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SharedUnionFieldsDeep2",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 959,
                  "end": 981
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSUnionType",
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
                                "name": "tuple",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 987,
                                "end": 992
                              },
                              "typeAnnotation": {
                                "type": "TSTypeAnnotation",
                                "typeAnnotation": {
                                  "type": "TSTupleType",
                                  "elementTypes": [
                                    {
                                      "type": "TSNumberKeyword",
                                      "start": 995,
                                      "end": 1001
                                    }
                                  ],
                                  "start": 994,
                                  "end": 1002
                                },
                                "start": 992,
                                "end": 1002
                              },
                              "accessibility": null,
                              "static": false,
                              "start": 987,
                              "end": 1002
                            }
                          ],
                          "start": 985,
                          "end": 1004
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
                                "name": "tuple",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 1009,
                                "end": 1014
                              },
                              "typeAnnotation": {
                                "type": "TSTypeAnnotation",
                                "typeAnnotation": {
                                  "type": "TSTupleType",
                                  "elementTypes": [
                                    {
                                      "type": "TSNumberKeyword",
                                      "start": 1017,
                                      "end": 1023
                                    },
                                    {
                                      "type": "TSStringKeyword",
                                      "start": 1025,
                                      "end": 1031
                                    }
                                  ],
                                  "start": 1016,
                                  "end": 1032
                                },
                                "start": 1014,
                                "end": 1032
                              },
                              "accessibility": null,
                              "static": false,
                              "start": 1009,
                              "end": 1032
                            }
                          ],
                          "start": 1007,
                          "end": 1034
                        }
                      ],
                      "start": 985,
                      "end": 1034
                    }
                  ],
                  "start": 981,
                  "end": 1036
                },
                "start": 959,
                "end": 1036
              },
              "start": 957,
              "end": 1036
            },
            "start": 950,
            "end": 1036
          },
          "init": null,
          "definite": false,
          "start": 950,
          "end": 1036
        }
      ],
      "declare": true,
      "start": 936,
      "end": 1037
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SharedUnionFieldsDeepMappedType3",
        "optional": false,
        "typeAnnotation": null,
        "start": 1114,
        "end": 1146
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
              "start": 1147,
              "end": 1148
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1147,
            "end": 1148
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 1150,
              "end": 1151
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
                  "start": 1166,
                  "end": 1167
                },
                "typeArguments": null,
                "start": 1166,
                "end": 1167
              },
              "start": 1160,
              "end": 1167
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
                  "start": 1176,
                  "end": 1177
                },
                "typeArguments": null,
                "start": 1176,
                "end": 1177
              },
              "start": 1170,
              "end": 1177
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 1150,
            "end": 1177
          }
        ],
        "start": 1146,
        "end": 1178
      },
      "typeAnnotation": {
        "type": "TSIntersectionType",
        "types": [
          {
            "type": "TSMappedType",
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "Key",
              "optional": false,
              "typeAnnotation": null,
              "start": 1186,
              "end": 1189
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "K",
                "optional": false,
                "typeAnnotation": null,
                "start": 1193,
                "end": 1194
              },
              "typeArguments": null,
              "start": 1193,
              "end": 1194
            },
            "nameType": null,
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "SharedUnionFieldsDeep3",
                "optional": false,
                "typeAnnotation": null,
                "start": 1197,
                "end": 1219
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
                        "start": 1220,
                        "end": 1221
                      },
                      "typeArguments": null,
                      "start": 1220,
                      "end": 1221
                    },
                    "indexType": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Key",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1222,
                        "end": 1225
                      },
                      "typeArguments": null,
                      "start": 1222,
                      "end": 1225
                    },
                    "start": 1220,
                    "end": 1226
                  }
                ],
                "start": 1219,
                "end": 1227
              },
              "start": 1197,
              "end": 1227
            },
            "optional": false,
            "readonly": null,
            "start": 1181,
            "end": 1230
          },
          {
            "type": "TSUnknownKeyword",
            "start": 1233,
            "end": 1240
          }
        ],
        "start": 1181,
        "end": 1240
      },
      "declare": false,
      "start": 1109,
      "end": 1241
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SharedUnionFieldsDeep3",
        "optional": false,
        "typeAnnotation": null,
        "start": 1248,
        "end": 1270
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
              "start": 1271,
              "end": 1272
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1271,
            "end": 1272
          }
        ],
        "start": 1270,
        "end": 1273
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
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
                "start": 1277,
                "end": 1278
              },
              "typeArguments": null,
              "start": 1277,
              "end": 1278
            }
          ],
          "start": 1276,
          "end": 1279
        },
        "extendsType": {
          "type": "TSTupleType",
          "elementTypes": [
            {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSUnknownKeyword",
                "start": 1289,
                "end": 1296
              },
              "start": 1289,
              "end": 1298
            }
          ],
          "start": 1288,
          "end": 1299
        },
        "trueType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 1366,
              "end": 1367
            },
            "start": 1366,
            "end": 1367
          },
          "extendsType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 1376,
                "end": 1377
              },
              "typeArguments": null,
              "start": 1376,
              "end": 1377
            },
            "indexType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "length",
                "raw": "\"length\"",
                "start": 1378,
                "end": 1386
              },
              "start": 1378,
              "end": 1386
            },
            "start": 1376,
            "end": 1387
          },
          "trueType": {
            "type": "TSTupleType",
            "elementTypes": [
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
                    "start": 1395,
                    "end": 1396
                  },
                  "typeArguments": null,
                  "start": 1395,
                  "end": 1396
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": 0,
                    "raw": "0",
                    "start": 1397,
                    "end": 1398
                  },
                  "start": 1397,
                  "end": 1398
                },
                "start": 1395,
                "end": 1399
              }
            ],
            "start": 1394,
            "end": 1400
          },
          "falseType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 1407,
              "end": 1408
            },
            "typeArguments": null,
            "start": 1407,
            "end": 1408
          },
          "start": 1366,
          "end": 1408
        },
        "falseType": {
          "type": "TSConditionalType",
          "checkType": {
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
                "start": 1419,
                "end": 1420
              },
              "typeArguments": null,
              "start": 1419,
              "end": 1420
            },
            "start": 1413,
            "end": 1420
          },
          "extendsType": {
            "type": "TSInferType",
            "typeParameter": {
              "type": "TSTypeParameter",
              "name": {
                "type": "Identifier",
                "decorators": [],
                "name": "CommonKeys",
                "optional": false,
                "typeAnnotation": null,
                "start": 1435,
                "end": 1445
              },
              "constraint": null,
              "default": null,
              "in": false,
              "out": false,
              "const": false,
              "start": 1435,
              "end": 1445
            },
            "start": 1429,
            "end": 1445
          },
          "trueType": {
            "type": "TSConditionalType",
            "checkType": {
              "type": "TSConditionalType",
              "checkType": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "CommonKeys",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1452,
                      "end": 1462
                    },
                    "typeArguments": null,
                    "start": 1452,
                    "end": 1462
                  }
                ],
                "start": 1451,
                "end": 1463
              },
              "extendsType": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSNeverKeyword",
                    "start": 1473,
                    "end": 1478
                  }
                ],
                "start": 1472,
                "end": 1479
              },
              "trueType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 1482,
                  "end": 1486
                },
                "start": 1482,
                "end": 1486
              },
              "falseType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": false,
                  "raw": "false",
                  "start": 1489,
                  "end": 1494
                },
                "start": 1489,
                "end": 1494
              },
              "start": 1451,
              "end": 1494
            },
            "extendsType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": false,
                "raw": "false",
                "start": 1504,
                "end": 1509
              },
              "start": 1504,
              "end": 1509
            },
            "trueType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "SharedUnionFieldsDeepMappedType3",
                "optional": false,
                "typeAnnotation": null,
                "start": 1516,
                "end": 1548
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
                      "start": 1549,
                      "end": 1550
                    },
                    "typeArguments": null,
                    "start": 1549,
                    "end": 1550
                  }
                ],
                "start": 1548,
                "end": 1551
              },
              "start": 1516,
              "end": 1551
            },
            "falseType": {
              "type": "TSTypeLiteral",
              "members": [],
              "start": 1558,
              "end": 1560
            },
            "start": 1450,
            "end": 1560
          },
          "falseType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 1565,
              "end": 1566
            },
            "typeArguments": null,
            "start": 1565,
            "end": 1566
          },
          "start": 1413,
          "end": 1566
        },
        "start": 1276,
        "end": 1566
      },
      "declare": false,
      "start": 1243,
      "end": 1567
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
            "name": "actual3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SharedUnionFieldsDeep3",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1621,
                  "end": 1643
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSUnionType",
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
                                "name": "tuple",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 1649,
                                "end": 1654
                              },
                              "typeAnnotation": {
                                "type": "TSTypeAnnotation",
                                "typeAnnotation": {
                                  "type": "TSTupleType",
                                  "elementTypes": [
                                    {
                                      "type": "TSNumberKeyword",
                                      "start": 1657,
                                      "end": 1663
                                    }
                                  ],
                                  "start": 1656,
                                  "end": 1664
                                },
                                "start": 1654,
                                "end": 1664
                              },
                              "accessibility": null,
                              "static": false,
                              "start": 1649,
                              "end": 1664
                            }
                          ],
                          "start": 1647,
                          "end": 1666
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
                                "name": "tuple",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 1671,
                                "end": 1676
                              },
                              "typeAnnotation": {
                                "type": "TSTypeAnnotation",
                                "typeAnnotation": {
                                  "type": "TSTupleType",
                                  "elementTypes": [
                                    {
                                      "type": "TSNumberKeyword",
                                      "start": 1679,
                                      "end": 1685
                                    },
                                    {
                                      "type": "TSStringKeyword",
                                      "start": 1687,
                                      "end": 1693
                                    }
                                  ],
                                  "start": 1678,
                                  "end": 1694
                                },
                                "start": 1676,
                                "end": 1694
                              },
                              "accessibility": null,
                              "static": false,
                              "start": 1671,
                              "end": 1694
                            }
                          ],
                          "start": 1669,
                          "end": 1696
                        }
                      ],
                      "start": 1647,
                      "end": 1696
                    }
                  ],
                  "start": 1643,
                  "end": 1698
                },
                "start": 1621,
                "end": 1698
              },
              "start": 1619,
              "end": 1698
            },
            "start": 1612,
            "end": 1698
          },
          "init": null,
          "definite": false,
          "start": 1612,
          "end": 1698
        }
      ],
      "declare": true,
      "start": 1598,
      "end": 1699
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 1699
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
    "value": "SharedUnionFieldsDeep1",
    "start": 5,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 27,
    "end": 28
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 28,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 29,
    "end": 30
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 31,
    "end": 32
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 33,
    "end": 34
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 34,
    "end": 35
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 35,
    "end": 36
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 37,
    "end": 44
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 45,
    "end": 46
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 46,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 53,
    "end": 54
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 54,
    "end": 55
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 55,
    "end": 56
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 59,
    "end": 60
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 123,
    "end": 124
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 125,
    "end": 132
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 133,
    "end": 134
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 134,
    "end": 135
  },
  {
    "type": "String",
    "value": "\"length\"",
    "start": 135,
    "end": 143
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 143,
    "end": 144
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 149,
    "end": 150
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 151,
    "end": 152
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 152,
    "end": 153
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 153,
    "end": 154
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 154,
    "end": 155
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 155,
    "end": 156
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 156,
    "end": 157
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 162,
    "end": 163
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 164,
    "end": 165
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 168,
    "end": 169
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 170,
    "end": 175
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 176,
    "end": 177
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 178,
    "end": 185
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 186,
    "end": 191
  },
  {
    "type": "Identifier",
    "value": "CommonKeys",
    "start": 192,
    "end": 202
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 205,
    "end": 206
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 207,
    "end": 208
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 208,
    "end": 209
  },
  {
    "type": "Identifier",
    "value": "CommonKeys",
    "start": 209,
    "end": 219
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 219,
    "end": 220
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 221,
    "end": 228
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 229,
    "end": 230
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 230,
    "end": 235
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 235,
    "end": 236
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 237,
    "end": 238
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 239,
    "end": 243
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 244,
    "end": 245
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 246,
    "end": 251
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 251,
    "end": 252
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 253,
    "end": 260
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 261,
    "end": 266
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 271,
    "end": 272
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 273,
    "end": 274
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 283,
    "end": 284
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 284,
    "end": 287
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 288,
    "end": 290
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 291,
    "end": 296
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 297,
    "end": 298
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 298,
    "end": 299
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 299,
    "end": 300
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeep1",
    "start": 301,
    "end": 323
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 323,
    "end": 324
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 324,
    "end": 325
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 325,
    "end": 326
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 326,
    "end": 329
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 329,
    "end": 330
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 330,
    "end": 331
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 331,
    "end": 332
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 339,
    "end": 340
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 345,
    "end": 346
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 347,
    "end": 348
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 348,
    "end": 349
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 352,
    "end": 353
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 354,
    "end": 355
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 355,
    "end": 356
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 373,
    "end": 380
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 381,
    "end": 386
  },
  {
    "type": "Identifier",
    "value": "actual1",
    "start": 387,
    "end": 394
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 394,
    "end": 395
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeep1",
    "start": 396,
    "end": 418
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 418,
    "end": 419
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 422,
    "end": 423
  },
  {
    "type": "Identifier",
    "value": "tuple",
    "start": 424,
    "end": 429
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 429,
    "end": 430
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 431,
    "end": 432
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 432,
    "end": 438
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 438,
    "end": 439
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 440,
    "end": 441
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 442,
    "end": 443
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 444,
    "end": 445
  },
  {
    "type": "Identifier",
    "value": "tuple",
    "start": 446,
    "end": 451
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 451,
    "end": 452
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 453,
    "end": 454
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 454,
    "end": 460
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 460,
    "end": 461
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 462,
    "end": 468
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 468,
    "end": 469
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 470,
    "end": 471
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 472,
    "end": 473
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 473,
    "end": 474
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 476,
    "end": 480
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeep2",
    "start": 481,
    "end": 503
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 503,
    "end": 504
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 504,
    "end": 505
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 505,
    "end": 506
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 507,
    "end": 508
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 509,
    "end": 510
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 510,
    "end": 511
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 511,
    "end": 512
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 513,
    "end": 520
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 521,
    "end": 522
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 522,
    "end": 529
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 529,
    "end": 530
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 530,
    "end": 531
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 531,
    "end": 532
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 535,
    "end": 536
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 599,
    "end": 600
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 601,
    "end": 608
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 609,
    "end": 610
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 610,
    "end": 611
  },
  {
    "type": "String",
    "value": "\"length\"",
    "start": 611,
    "end": 619
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 619,
    "end": 620
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 625,
    "end": 626
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 627,
    "end": 628
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 628,
    "end": 629
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 629,
    "end": 630
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 630,
    "end": 631
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 631,
    "end": 632
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 632,
    "end": 633
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 638,
    "end": 639
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 640,
    "end": 641
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 644,
    "end": 645
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 646,
    "end": 651
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 652,
    "end": 653
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 654,
    "end": 661
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 662,
    "end": 667
  },
  {
    "type": "Identifier",
    "value": "CommonKeys",
    "start": 668,
    "end": 678
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 681,
    "end": 682
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 683,
    "end": 684
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 684,
    "end": 685
  },
  {
    "type": "Identifier",
    "value": "CommonKeys",
    "start": 685,
    "end": 695
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 695,
    "end": 696
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 697,
    "end": 704
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 705,
    "end": 706
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 706,
    "end": 711
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 711,
    "end": 712
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 713,
    "end": 714
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 715,
    "end": 719
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 720,
    "end": 721
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 722,
    "end": 727
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 727,
    "end": 728
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 729,
    "end": 736
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 737,
    "end": 742
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 747,
    "end": 748
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 749,
    "end": 754
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 755,
    "end": 756
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 757,
    "end": 764
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 765,
    "end": 770
  },
  {
    "type": "Identifier",
    "value": "Keys",
    "start": 771,
    "end": 775
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 776,
    "end": 783
  },
  {
    "type": "Identifier",
    "value": "PropertyKey",
    "start": 784,
    "end": 795
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 802,
    "end": 803
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 804,
    "end": 805
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 816,
    "end": 817
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 817,
    "end": 820
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 821,
    "end": 823
  },
  {
    "type": "Identifier",
    "value": "Keys",
    "start": 824,
    "end": 828
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 828,
    "end": 829
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 829,
    "end": 830
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeep2",
    "start": 831,
    "end": 853
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 853,
    "end": 854
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 854,
    "end": 855
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 855,
    "end": 856
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 856,
    "end": 859
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 860,
    "end": 861
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 862,
    "end": 867
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 868,
    "end": 869
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 869,
    "end": 870
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 870,
    "end": 871
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 871,
    "end": 872
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 881,
    "end": 882
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 889,
    "end": 890
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 891,
    "end": 896
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 901,
    "end": 902
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 903,
    "end": 904
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 904,
    "end": 905
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 908,
    "end": 909
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 910,
    "end": 911
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 911,
    "end": 912
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 936,
    "end": 943
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 944,
    "end": 949
  },
  {
    "type": "Identifier",
    "value": "actual2",
    "start": 950,
    "end": 957
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 957,
    "end": 958
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeep2",
    "start": 959,
    "end": 981
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 981,
    "end": 982
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 985,
    "end": 986
  },
  {
    "type": "Identifier",
    "value": "tuple",
    "start": 987,
    "end": 992
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 992,
    "end": 993
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 994,
    "end": 995
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 995,
    "end": 1001
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1001,
    "end": 1002
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1003,
    "end": 1004
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1005,
    "end": 1006
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1007,
    "end": 1008
  },
  {
    "type": "Identifier",
    "value": "tuple",
    "start": 1009,
    "end": 1014
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1014,
    "end": 1015
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1016,
    "end": 1017
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1017,
    "end": 1023
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1023,
    "end": 1024
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1025,
    "end": 1031
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1031,
    "end": 1032
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1033,
    "end": 1034
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1035,
    "end": 1036
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1036,
    "end": 1037
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1109,
    "end": 1113
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeepMappedType3",
    "start": 1114,
    "end": 1146
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1146,
    "end": 1147
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1147,
    "end": 1148
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1148,
    "end": 1149
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1150,
    "end": 1151
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1152,
    "end": 1159
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 1160,
    "end": 1165
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1166,
    "end": 1167
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1168,
    "end": 1169
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 1170,
    "end": 1175
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1176,
    "end": 1177
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1177,
    "end": 1178
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1179,
    "end": 1180
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1181,
    "end": 1182
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1185,
    "end": 1186
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1186,
    "end": 1189
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 1190,
    "end": 1192
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1193,
    "end": 1194
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1194,
    "end": 1195
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1195,
    "end": 1196
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeep3",
    "start": 1197,
    "end": 1219
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1219,
    "end": 1220
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1220,
    "end": 1221
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1221,
    "end": 1222
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1222,
    "end": 1225
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1225,
    "end": 1226
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1226,
    "end": 1227
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1227,
    "end": 1228
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1229,
    "end": 1230
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1231,
    "end": 1232
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 1233,
    "end": 1240
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1240,
    "end": 1241
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1243,
    "end": 1247
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeep3",
    "start": 1248,
    "end": 1270
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1270,
    "end": 1271
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1271,
    "end": 1272
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1272,
    "end": 1273
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1274,
    "end": 1275
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1276,
    "end": 1277
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1277,
    "end": 1278
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1278,
    "end": 1279
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1280,
    "end": 1287
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1288,
    "end": 1289
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 1289,
    "end": 1296
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1296,
    "end": 1297
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1297,
    "end": 1298
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1298,
    "end": 1299
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1302,
    "end": 1303
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1366,
    "end": 1367
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1368,
    "end": 1375
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1376,
    "end": 1377
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1377,
    "end": 1378
  },
  {
    "type": "String",
    "value": "\"length\"",
    "start": 1378,
    "end": 1386
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1386,
    "end": 1387
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1392,
    "end": 1393
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1394,
    "end": 1395
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1395,
    "end": 1396
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1396,
    "end": 1397
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1397,
    "end": 1398
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1398,
    "end": 1399
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1399,
    "end": 1400
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1405,
    "end": 1406
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1407,
    "end": 1408
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1411,
    "end": 1412
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 1413,
    "end": 1418
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1419,
    "end": 1420
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1421,
    "end": 1428
  },
  {
    "type": "Identifier",
    "value": "infer",
    "start": 1429,
    "end": 1434
  },
  {
    "type": "Identifier",
    "value": "CommonKeys",
    "start": 1435,
    "end": 1445
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1448,
    "end": 1449
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1450,
    "end": 1451
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1451,
    "end": 1452
  },
  {
    "type": "Identifier",
    "value": "CommonKeys",
    "start": 1452,
    "end": 1462
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1462,
    "end": 1463
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1464,
    "end": 1471
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1472,
    "end": 1473
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 1473,
    "end": 1478
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1478,
    "end": 1479
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1480,
    "end": 1481
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1482,
    "end": 1486
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1487,
    "end": 1488
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1489,
    "end": 1494
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1494,
    "end": 1495
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1496,
    "end": 1503
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1504,
    "end": 1509
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1514,
    "end": 1515
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeepMappedType3",
    "start": 1516,
    "end": 1548
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1548,
    "end": 1549
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1549,
    "end": 1550
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1550,
    "end": 1551
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1556,
    "end": 1557
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1558,
    "end": 1559
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1559,
    "end": 1560
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1563,
    "end": 1564
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1565,
    "end": 1566
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1566,
    "end": 1567
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1598,
    "end": 1605
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1606,
    "end": 1611
  },
  {
    "type": "Identifier",
    "value": "actual3",
    "start": 1612,
    "end": 1619
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1619,
    "end": 1620
  },
  {
    "type": "Identifier",
    "value": "SharedUnionFieldsDeep3",
    "start": 1621,
    "end": 1643
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1643,
    "end": 1644
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1647,
    "end": 1648
  },
  {
    "type": "Identifier",
    "value": "tuple",
    "start": 1649,
    "end": 1654
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1654,
    "end": 1655
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1656,
    "end": 1657
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1657,
    "end": 1663
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1663,
    "end": 1664
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1665,
    "end": 1666
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1667,
    "end": 1668
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1669,
    "end": 1670
  },
  {
    "type": "Identifier",
    "value": "tuple",
    "start": 1671,
    "end": 1676
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1676,
    "end": 1677
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1678,
    "end": 1679
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1679,
    "end": 1685
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1685,
    "end": 1686
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1687,
    "end": 1693
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1693,
    "end": 1694
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1695,
    "end": 1696
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1697,
    "end": 1698
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1698,
    "end": 1699
  }
]
```
