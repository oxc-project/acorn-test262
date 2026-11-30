__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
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
            "name": "K1",
            "optional": false,
            "typeAnnotation": null,
            "start": 63,
            "end": 65
          },
          "init": {
            "type": "Literal",
            "value": "a",
            "raw": "'a'",
            "start": 68,
            "end": 71
          },
          "definite": false,
          "start": 63,
          "end": 71
        },
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "K2",
            "optional": false,
            "typeAnnotation": null,
            "start": 73,
            "end": 75
          },
          "init": {
            "type": "Literal",
            "value": "b",
            "raw": "'b'",
            "start": 78,
            "end": 81
          },
          "definite": false,
          "start": 73,
          "end": 81
        }
      ],
      "declare": false,
      "start": 57,
      "end": 82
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
            "name": "Computed",
            "optional": false,
            "typeAnnotation": null,
            "start": 107,
            "end": 115
          },
          "init": {
            "type": "TSAsExpression",
            "expression": {
              "type": "ObjectExpression",
              "properties": [
                {
                  "type": "Property",
                  "kind": "init",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "K1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 120,
                    "end": 122
                  },
                  "value": {
                    "type": "Literal",
                    "value": "x",
                    "raw": "'x'",
                    "start": 125,
                    "end": 128
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": true,
                  "optional": false,
                  "start": 119,
                  "end": 128
                },
                {
                  "type": "Property",
                  "kind": "init",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "K2",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 131,
                    "end": 133
                  },
                  "value": {
                    "type": "Literal",
                    "value": "y",
                    "raw": "'y'",
                    "start": 136,
                    "end": 139
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": true,
                  "optional": false,
                  "start": 130,
                  "end": 139
                }
              ],
              "start": 118,
              "end": 140
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "const",
                "optional": false,
                "typeAnnotation": null,
                "start": 144,
                "end": 149
              },
              "typeArguments": null,
              "start": 144,
              "end": 149
            },
            "start": 118,
            "end": 149
          },
          "definite": false,
          "start": 107,
          "end": 149
        }
      ],
      "declare": false,
      "start": 101,
      "end": 150
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "computedKey",
        "optional": false,
        "typeAnnotation": null,
        "start": 168,
        "end": 179
      },
      "generator": false,
      "async": false,
      "declare": true,
      "typeParameters": null,
      "params": [],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeOperator",
          "operator": "keyof",
          "typeAnnotation": {
            "type": "TSTypeQuery",
            "exprName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Computed",
              "optional": false,
              "typeAnnotation": null,
              "start": 196,
              "end": 204
            },
            "typeArguments": null,
            "start": 189,
            "end": 204
          },
          "start": 183,
          "end": 204
        },
        "start": 181,
        "end": 204
      },
      "body": null,
      "expression": false,
      "start": 151,
      "end": 205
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
            "name": "wrapComputed",
            "optional": false,
            "typeAnnotation": null,
            "start": 212,
            "end": 224
          },
          "init": {
            "type": "ArrowFunctionExpression",
            "expression": true,
            "async": false,
            "typeParameters": null,
            "params": [],
            "returnType": null,
            "body": {
              "type": "ObjectExpression",
              "properties": [
                {
                  "type": "Property",
                  "kind": "init",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "key",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 235,
                    "end": 238
                  },
                  "value": {
                    "type": "CallExpression",
                    "callee": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "computedKey",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 240,
                      "end": 251
                    },
                    "typeArguments": null,
                    "arguments": [],
                    "optional": false,
                    "start": 240,
                    "end": 253
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 235,
                  "end": 253
                }
              ],
              "start": 234,
              "end": 254
            },
            "id": null,
            "generator": false,
            "start": 227,
            "end": 255
          },
          "definite": false,
          "start": 212,
          "end": 255
        }
      ],
      "declare": false,
      "start": 206,
      "end": 256
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": {
        "type": "VariableDeclaration",
        "kind": "const",
        "declarations": [
          {
            "type": "VariableDeclarator",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "fromComputed",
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
                        "name": "key",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 285,
                        "end": 288
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSUnionType",
                          "types": [
                            {
                              "type": "TSLiteralType",
                              "literal": {
                                "type": "Literal",
                                "value": "a",
                                "raw": "'a'",
                                "start": 290,
                                "end": 293
                              },
                              "start": 290,
                              "end": 293
                            },
                            {
                              "type": "TSLiteralType",
                              "literal": {
                                "type": "Literal",
                                "value": "b",
                                "raw": "'b'",
                                "start": 296,
                                "end": 299
                              },
                              "start": 296,
                              "end": 299
                            }
                          ],
                          "start": 290,
                          "end": 299
                        },
                        "start": 288,
                        "end": 299
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 285,
                      "end": 299
                    }
                  ],
                  "start": 284,
                  "end": 300
                },
                "start": 282,
                "end": 300
              },
              "start": 270,
              "end": 300
            },
            "init": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "wrapComputed",
                "optional": false,
                "typeAnnotation": null,
                "start": 303,
                "end": 315
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 303,
              "end": 317
            },
            "definite": false,
            "start": 270,
            "end": 317
          }
        ],
        "declare": false,
        "start": 264,
        "end": 318
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 257,
      "end": 318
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
            "name": "Literal",
            "optional": false,
            "typeAnnotation": null,
            "start": 342,
            "end": 349
          },
          "init": {
            "type": "TSAsExpression",
            "expression": {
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
                    "start": 353,
                    "end": 354
                  },
                  "value": {
                    "type": "Literal",
                    "value": "x",
                    "raw": "'x'",
                    "start": 356,
                    "end": 359
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 353,
                  "end": 359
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
                    "start": 361,
                    "end": 362
                  },
                  "value": {
                    "type": "Literal",
                    "value": "y",
                    "raw": "'y'",
                    "start": 364,
                    "end": 367
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 361,
                  "end": 367
                }
              ],
              "start": 352,
              "end": 368
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "const",
                "optional": false,
                "typeAnnotation": null,
                "start": 372,
                "end": 377
              },
              "typeArguments": null,
              "start": 372,
              "end": 377
            },
            "start": 352,
            "end": 377
          },
          "definite": false,
          "start": 342,
          "end": 377
        }
      ],
      "declare": false,
      "start": 336,
      "end": 378
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "literalKey",
        "optional": false,
        "typeAnnotation": null,
        "start": 396,
        "end": 406
      },
      "generator": false,
      "async": false,
      "declare": true,
      "typeParameters": null,
      "params": [],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTypeOperator",
          "operator": "keyof",
          "typeAnnotation": {
            "type": "TSTypeQuery",
            "exprName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Literal",
              "optional": false,
              "typeAnnotation": null,
              "start": 423,
              "end": 430
            },
            "typeArguments": null,
            "start": 416,
            "end": 430
          },
          "start": 410,
          "end": 430
        },
        "start": 408,
        "end": 430
      },
      "body": null,
      "expression": false,
      "start": 379,
      "end": 431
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
            "name": "wrapLiteral",
            "optional": false,
            "typeAnnotation": null,
            "start": 438,
            "end": 449
          },
          "init": {
            "type": "ArrowFunctionExpression",
            "expression": true,
            "async": false,
            "typeParameters": null,
            "params": [],
            "returnType": null,
            "body": {
              "type": "ObjectExpression",
              "properties": [
                {
                  "type": "Property",
                  "kind": "init",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "key",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 460,
                    "end": 463
                  },
                  "value": {
                    "type": "CallExpression",
                    "callee": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "literalKey",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 465,
                      "end": 475
                    },
                    "typeArguments": null,
                    "arguments": [],
                    "optional": false,
                    "start": 465,
                    "end": 477
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 460,
                  "end": 477
                }
              ],
              "start": 459,
              "end": 478
            },
            "id": null,
            "generator": false,
            "start": 452,
            "end": 479
          },
          "definite": false,
          "start": 438,
          "end": 479
        }
      ],
      "declare": false,
      "start": 432,
      "end": 480
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": {
        "type": "VariableDeclaration",
        "kind": "const",
        "declarations": [
          {
            "type": "VariableDeclarator",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "fromLiteral",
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
                        "name": "key",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 508,
                        "end": 511
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSUnionType",
                          "types": [
                            {
                              "type": "TSLiteralType",
                              "literal": {
                                "type": "Literal",
                                "value": "a",
                                "raw": "'a'",
                                "start": 513,
                                "end": 516
                              },
                              "start": 513,
                              "end": 516
                            },
                            {
                              "type": "TSLiteralType",
                              "literal": {
                                "type": "Literal",
                                "value": "b",
                                "raw": "'b'",
                                "start": 519,
                                "end": 522
                              },
                              "start": 519,
                              "end": 522
                            }
                          ],
                          "start": 513,
                          "end": 522
                        },
                        "start": 511,
                        "end": 522
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 508,
                      "end": 522
                    }
                  ],
                  "start": 507,
                  "end": 523
                },
                "start": 505,
                "end": 523
              },
              "start": 494,
              "end": 523
            },
            "init": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "wrapLiteral",
                "optional": false,
                "typeAnnotation": null,
                "start": 526,
                "end": 537
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 526,
              "end": 539
            },
            "definite": false,
            "start": 494,
            "end": 539
          }
        ],
        "declare": false,
        "start": 488,
        "end": 540
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 481,
      "end": 540
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 540
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Keyword",
    "value": "const",
    "start": 57,
    "end": 62
  },
  {
    "type": "Identifier",
    "value": "K1",
    "start": 63,
    "end": 65
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 66,
    "end": 67
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 68,
    "end": 71
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 71,
    "end": 72
  },
  {
    "type": "Identifier",
    "value": "K2",
    "start": 73,
    "end": 75
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 76,
    "end": 77
  },
  {
    "type": "String",
    "value": "'b'",
    "start": 78,
    "end": 81
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 81,
    "end": 82
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 101,
    "end": 106
  },
  {
    "type": "Identifier",
    "value": "Computed",
    "start": 107,
    "end": 115
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 116,
    "end": 117
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 118,
    "end": 119
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 119,
    "end": 120
  },
  {
    "type": "Identifier",
    "value": "K1",
    "start": 120,
    "end": 122
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 122,
    "end": 123
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 123,
    "end": 124
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 125,
    "end": 128
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 128,
    "end": 129
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 130,
    "end": 131
  },
  {
    "type": "Identifier",
    "value": "K2",
    "start": 131,
    "end": 133
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 133,
    "end": 134
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 134,
    "end": 135
  },
  {
    "type": "String",
    "value": "'y'",
    "start": 136,
    "end": 139
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 139,
    "end": 140
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 141,
    "end": 143
  },
  {
    "type": "Identifier",
    "value": "const",
    "start": 144,
    "end": 149
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 149,
    "end": 150
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 151,
    "end": 158
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 159,
    "end": 167
  },
  {
    "type": "Identifier",
    "value": "computedKey",
    "start": 168,
    "end": 179
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 179,
    "end": 180
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 180,
    "end": 181
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 181,
    "end": 182
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 183,
    "end": 188
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 189,
    "end": 195
  },
  {
    "type": "Identifier",
    "value": "Computed",
    "start": 196,
    "end": 204
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 204,
    "end": 205
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 206,
    "end": 211
  },
  {
    "type": "Identifier",
    "value": "wrapComputed",
    "start": 212,
    "end": 224
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 225,
    "end": 226
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 227,
    "end": 228
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 228,
    "end": 229
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 230,
    "end": 232
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 233,
    "end": 234
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 234,
    "end": 235
  },
  {
    "type": "Identifier",
    "value": "key",
    "start": 235,
    "end": 238
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 238,
    "end": 239
  },
  {
    "type": "Identifier",
    "value": "computedKey",
    "start": 240,
    "end": 251
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 251,
    "end": 252
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 252,
    "end": 253
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 253,
    "end": 254
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 254,
    "end": 255
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 255,
    "end": 256
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 257,
    "end": 263
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 264,
    "end": 269
  },
  {
    "type": "Identifier",
    "value": "fromComputed",
    "start": 270,
    "end": 282
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 282,
    "end": 283
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 284,
    "end": 285
  },
  {
    "type": "Identifier",
    "value": "key",
    "start": 285,
    "end": 288
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 288,
    "end": 289
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 290,
    "end": 293
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 294,
    "end": 295
  },
  {
    "type": "String",
    "value": "'b'",
    "start": 296,
    "end": 299
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 299,
    "end": 300
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 301,
    "end": 302
  },
  {
    "type": "Identifier",
    "value": "wrapComputed",
    "start": 303,
    "end": 315
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 315,
    "end": 316
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 316,
    "end": 317
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 317,
    "end": 318
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 336,
    "end": 341
  },
  {
    "type": "Identifier",
    "value": "Literal",
    "start": 342,
    "end": 349
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 350,
    "end": 351
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 352,
    "end": 353
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 353,
    "end": 354
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 354,
    "end": 355
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 356,
    "end": 359
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 359,
    "end": 360
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 361,
    "end": 362
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 362,
    "end": 363
  },
  {
    "type": "String",
    "value": "'y'",
    "start": 364,
    "end": 367
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 367,
    "end": 368
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 369,
    "end": 371
  },
  {
    "type": "Identifier",
    "value": "const",
    "start": 372,
    "end": 377
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 377,
    "end": 378
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 379,
    "end": 386
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 387,
    "end": 395
  },
  {
    "type": "Identifier",
    "value": "literalKey",
    "start": 396,
    "end": 406
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 406,
    "end": 407
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 407,
    "end": 408
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 408,
    "end": 409
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 410,
    "end": 415
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 416,
    "end": 422
  },
  {
    "type": "Identifier",
    "value": "Literal",
    "start": 423,
    "end": 430
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 430,
    "end": 431
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 432,
    "end": 437
  },
  {
    "type": "Identifier",
    "value": "wrapLiteral",
    "start": 438,
    "end": 449
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 450,
    "end": 451
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 452,
    "end": 453
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 453,
    "end": 454
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 455,
    "end": 457
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 458,
    "end": 459
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 459,
    "end": 460
  },
  {
    "type": "Identifier",
    "value": "key",
    "start": 460,
    "end": 463
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 463,
    "end": 464
  },
  {
    "type": "Identifier",
    "value": "literalKey",
    "start": 465,
    "end": 475
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 475,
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
    "value": "}",
    "start": 477,
    "end": 478
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 478,
    "end": 479
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 479,
    "end": 480
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 481,
    "end": 487
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 488,
    "end": 493
  },
  {
    "type": "Identifier",
    "value": "fromLiteral",
    "start": 494,
    "end": 505
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 505,
    "end": 506
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 507,
    "end": 508
  },
  {
    "type": "Identifier",
    "value": "key",
    "start": 508,
    "end": 511
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 511,
    "end": 512
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 513,
    "end": 516
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 517,
    "end": 518
  },
  {
    "type": "String",
    "value": "'b'",
    "start": 519,
    "end": 522
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 522,
    "end": 523
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 524,
    "end": 525
  },
  {
    "type": "Identifier",
    "value": "wrapLiteral",
    "start": 526,
    "end": 537
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 537,
    "end": 538
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 538,
    "end": 539
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 539,
    "end": 540
  }
]
```
