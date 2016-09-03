# FLSH Format
* Playground OSSで使われているFLSHの解析(途中まで)の結果をまとめておきます

* Base Table

 |     Type     | Size(byte) |                              Comment                               |
 |--------------|------------|--------------------------------------------------------------------|
 | String       | 4          | 識別子 (FLSH)                                                      |
 | Numeric      | 4          | Size                                                               |
 | Numeric      | 2          | ファイル名のoffset値                                               |
 | String       | offset     | F+ファイル名                                                       |
 | Numeric      | 2          | msPerFrame                                                         |
 | Numeric      | 2          | uiStringCount                                                      |
 | Numeric      | 2          | uiTotalCharsCount                                                  |
 | uiStringType | N          | uiStringCount=0xFFFFの場合挿入                                     |
 | Numeric      | 2          | 文字列の長さ                                                       |
 | String       | offset     | 上記の文字列の長さ分 この二つはループで繰り返しuiStringCount分続く |
 | Numeric      | 4          | uiMatrixCount                                                      |
 | Numeric      | 4          | floatCount           m_aMatrixDataの数                             |
 | Float        | 4*         | floatCount分のfloat値 m_aMatrixData                                |
 | Numeric      | 1          | MatrixType                                                         |
 | Numeric      | 4          | MatrixDataIndex, この二つは繰り返しループ m_uiMatrixCount分        |
 | Numeric      | 4          | Stream size                                                       |
 | Numeric      | 4*         | Stream Instructions StreamSize分格納される                         |
 | Numeric      | 2          | uiMovieCount                                                       |
 | Numeric      | 4*         | Movie infos uiMovieCount * SIZE_MOVIE_INFO分ループする             |



* uiStringTypeTable

|    Type    | Size(byte) |               Comment                |
|------------|------------|--------------------------------------|
| Numeric    | 2          | uiSoundCount                         |
| Numeric    | 2*         | Sound name index  * uiSoundCount     |
| Numeric    | 4          | uiIndexTotal                         |
| Numeric    | 2          | uiShapeCount                         |
| pIndexType | N          | uiIndexTotal分の配列が作れた場合挿入 |
| Numeric    | 2          | uiStringCount                        |

* pindexTypeTable

|    Type    | Size(byte) |             Comment             |
|------------|------------|---------------------------------|
| Numeric    |          2 | shapeID                         |
| Numeric    |          2 | styleCount                      |
| ShapeStyle |            | styleCount != 0の時読み込まれる |


* ShapeStyle

|   Type  | Size(byte) |                  Comment                  |
|---------|------------|-------------------------------------------|
| Numeric | 4          | Index Buffer                              |
| Numeric | 2          | index Count                               |
| Numeric | 2*         | m_pIndex indexCount - indexBuffer分の配列 |
| Numeric | 2          | 頂点数 vertexCount                        |
| Numeric | 4          | XYBuffer(XYの位置？それぞれ2byteずつ？)   |
| Numeric | 4          | UVBuffer                                  |
| Numeric | 1          | StyleType                                 |
| Numeric | 4          | Color if styleType is FILL_COLOR          |

* MovieInfo(4 * 4 byte)

|   Type  | Size(byte) |                      Comment                       |
|---------|------------|----------------------------------------------------|
| Numeric |          4 | m_aConstantsにあるファイルの名前(0xFFFFはNULL_IDX) |
| Numeric |          4 | movie type                                         |
| Numeric |          4 | MOVIE start index                                  |
| Numeric |          4 | Movie end index                                    |

* Stream Instruction(MovieInstructionType == PLACE_OBJECT)

|   Type  | Size |                       Comment                       |
|---------|------|-----------------------------------------------------|
| Numeric |    4 | Movie instruction type                              |
| Numeric |    4 | Movie ID                                            |
| Numeric |    4 | Matrix Index                                        |
| Numeric |    4 | Matrix Color Index                                  |
| Numeric |    4 | Layer                                               |
| Numeric |    4 | Clip Layer if Movie instruction type is object clip |

- Stream Instruction(MovieInstruction == SHOW_FRAME)

  |Type|Size|Comment|
  |----|----|----|
  |Numeric|4|Movie Instruction type|
  |Numeric|4|lblCode|
  |Numeric|4|type|

    - m_disableJump is false
        - type is STOP_INSTRUCTION
	        
          | Type | Size | Comment|
          |-----|------|--------|
          | Numeric | 4 | Non Value |

        - type is GOTO_AND_STOP or GOTO_AND_PLAY
          
          | Type | Size | Comment|
          |-----|------|--------|
          | Numeric | 4 | frameTarget - 2 |

        - else

          | Type | Size | Comment |
          |------|------|---------|
          |Numeric|4|Non Value |

    - else

      | Type | Size | Comment |
      |------|------|---------|
      |Numeric|4|Non Value |

* Matrix

|   Type  | Size |     Comment     |
|---------|------|-----------------|
| Numeric |    4 | Matrix ID       |
| Float   |    4 | MatrixDataIndex |
|         |      |                 |

* SMatrix2D
  * 2行3列の行列
  * 左側2列は回転行列、右側1列は並進を表現する

``` math
\begin{matrix}
1 & 0 & TX \\
0 & 1 & TY
\end{matrix}
```

* SColorVector
  * 色情報を扱う行列
  * 4行1列

``` math
\begin{matrix}
R \\
G \\
B \\
A
\end{matrix}
```