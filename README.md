Computer Graphics HW4 - Shading

一、作業完成內容
本次作業完成以下四個主要項目：
Barycentric Coordinates 與 Perspective-Correct Interpolation    由AI協助完成
Phong Shading    由AI協助完成
Flat Shading    由AI協助完成
Gouraud Shading    由AI協助完成
程式使用 CPU rasterization pipeline。模型的三角形會先經過 Model、View、Projection 轉換，再於螢幕空間中進行三角形內部判斷、重心座標計算、深度測試與像素著色。三種 shading 方法共用 Phong illumination model，但光照計算的位置與插值的資料不同，因此呈現出不同的視覺效果。
------------------------------------------------------------------------------
二、Barycentric Coordinates
1. 功能
barycentric(Vector3 P, Vector4[] verts) 用來計算三角形內像素 P 相對於三個頂點的重心座標：
alpha：頂點 A 的權重
beta：頂點 B 的權重
gamma：頂點 C 的權重
三個權重滿足：

alpha + beta + gamma = 1

計算出的權重會交給 interpolation()，用於插值世界座標、法向量或頂點顏色。
2. Perspective-Correct Interpolation
由於三角形頂點經過透視投影後，螢幕空間中的線性插值不等同於原始 3D 空間中的線性插值，因此不能直接使用一般重心座標插值 varying variables。
程式先以 homogenized 後的 NDC 座標計算一般重心座標，再利用三個頂點原始 clip-space 的 w 值進行修正：

alpha' = (alpha / wA) / sum
beta'  = (beta  / wB) / sum
gamma' = (gamma / wC) / sum

sum = alpha / wA + beta / wB + gamma / wC

修正後的權重仍然滿足總和為 1，並可正確插值不同深度頂點之間的 varying variables。
3. 邊界處理
程式另外檢查以下狀況，以避免除以 0：
三個頂點共線，造成三角形面積接近 0
clip-space 的 w 接近 0
perspective correction 的正規化總和接近 0
------------------------------------------------------------------------------
三、Phong Illumination Model
三種 shading 均使用 Ambient、Diffuse 與 Specular 三部分組成最終顏色：

Final Color = Ambient + Diffuse + Specular

1. Ambient
Ambient 模擬環境中的間接光：

Ambient = albedo * AMBIENT_LIGHT

即使表面沒有直接朝向光源，仍保留基本亮度。
2. Diffuse
Diffuse 使用 Lambert's cosine law：

Diffuse = albedo * lightColor * Kd * intensity * max(dot(N, L), 0)

其中：
N：正規化後的表面法向量
L：由表面位置指向光源的單位向量
Kd：diffuse reflection coefficient，本作業設為 0.5
intensity：光源強度
當 dot(N, L) 小於 0 時，代表光源位於表面背面，因此 diffuse 設為 0。
3. Specular
Specular 使用反射向量計算高光：

R = 2 * dot(N, L) * N - L
Specular = lightColor * Ks * intensity * pow(max(dot(R, V), 0), m)

其中：
R：光線相對於法向量的反射方向
V：由表面位置指向相機的單位向量
Ks：specular reflection coefficient，本作業設為 0.5
m：shininess exponent，本作業設為 20
只有 dot(N, L) > 0 時才計算高光，以避免背光面產生不合理的 specular reflection。
4. 顏色範圍
最後將 RGB 分量限制在 [0, 1]，再由 renderer 轉換成 [0, 255] 的畫面顏色，避免光照相加後超出有效範圍。
------------------------------------------------------------------------------
四、Phong Shading
1. 資料流程
PhongMaterial 將以下資料傳入 PhongVertexShader：
Attributes
Object-space vertex position
Object-space vertex normal
Uniforms
MVP matrix
Model matrix M
Vertex Shader 計算並輸出：
gl_Position：clip-space 頂點位置
w_position：world-space 頂點位置
w_normal：world-space 頂點法向量
w_position 與 w_normal 經過 perspective-correct barycentric interpolation 後傳入 PhongFragmentShader。
2. Fragment Shader
Phong Shading 在每一個 fragment 中：
將插值後的法向量重新正規化
計算 fragment 指向光源的向量 L
計算 fragment 指向相機的向量 V
計算 Ambient、Diffuse 與 Specular
輸出最終 RGB 顏色
因為法向量與位置都是逐像素插值，並且光照在 Fragment Shader 中逐像素重新計算，所以表面亮度與高光變化最平滑。
3. 特性
高光位置較準確
曲面視覺效果最平滑
每個 fragment 都要進行向量正規化、dot product 與 pow()，計算量最高
------------------------------------------------------------------------------
五、Flat Shading
1. 資料流程
FlatMaterial 將以下資料傳入 FlatVertexShader：
Attributes
三角形的三個 object-space vertex positions
Uniforms
MVP matrix
Model matrix M
Object albedo
Kd、Ks、m
2. 面法向量
程式先將三個頂點轉換至 world space，再利用兩條邊計算面法向量：

edge1 = P1 - P0
edge2 = P2 - P0
faceNormal = normalize(cross(edge1, edge2))

若三角形退化、法向量長度接近 0，程式會使用預設法向量，避免正規化零向量。
3. 三角形中心光照
程式以三個 world-space 頂點的平均值作為三角形中心：

center = (P0 + P1 + P2) / 3

接著使用同一個 faceNormal 與 center 計算一次 Ambient、Diffuse 與 Specular。
4. 固定三角形顏色
計算完成後，三個頂點都輸出相同的 flatColor：

C0 = C1 = C2 = flatColor

因此即使 rasterizer 對顏色進行 barycentric interpolation，三角形內仍得到相同顏色：

C = alpha*C0 + beta*C1 + gamma*C2 = flatColor

Fragment Shader 只需回傳插值後的固定顏色。Flat Shading 能明顯呈現各三角形面的差異，計算量也低於 Gouraud 與 Phong Shading。
------------------------------------------------------------------------------
六、Gouraud Shading
1. 資料流程
GouraudMaterial 將以下資料傳入 GouraudVertexShader：
Attributes
Object-space vertex position
Object-space vertex normal
Uniforms
MVP matrix
Model matrix M
Object albedo
Kd、Ks、m
2. Vertex Shader 光照
Gouraud Shading 對三角形的每一個頂點分別進行：
計算 clip-space position
計算 world-space position
將 normal 轉換到 world space 並正規化
計算指向光源的 L
計算指向相機的 V
計算 Ambient、Diffuse 與 Specular
輸出該頂點的 vertexColor
3. Fragment Shader
三個頂點顏色經 perspective-correct barycentric interpolation 後，Fragment Shader 直接回傳插值顏色，不再重新計算光照。
4. 特性
表面比 Flat Shading 平滑
計算量低於 Phong Shading
高光只在頂點計算。如果高光位於三角形內部而非頂點附近，插值結果可能使高光變弱，甚至完全看不到
------------------------------------------------------------------------------
七、三種 Shading 比較
Shading	  光照計算位置	         三角形內插值資料	  視覺效果	                      計算量
Flat	    每個三角形一次	       固定顏色	          面與面之間界線明顯	            最低
Gouraud	  每個頂點一次	         頂點顏色	          較平滑，但可能遺失小範圍高光	    中等
Phong	    每個 fragment 一次	   世界位置與法向量	  最平滑，高光較準確	            最高
三種方法使用相同的 Phong illumination model，主要差異在於光照在哪一個 pipeline 階段計算，以及 rasterizer 插值的是顏色、法向量或位置。
------------------------------------------------------------------------------
八、Material 與 Shader 架構
本作業以 Material 作為模型資料與 Shader 之間的介面。每一種 Material 綁定對應的 Vertex Shader 與 Fragment Shader：

DepthMaterial   -> DepthVertexShader   + DepthFragmentShader
FlatMaterial    -> FlatVertexShader    + FlatFragmentShader
GouraudMaterial -> GouraudVertexShader + GouraudFragmentShader
PhongMaterial   -> PhongVertexShader   + PhongFragmentShader

Material.vertexShader() 負責整理 triangle attributes 與 uniforms，再呼叫對應 Vertex Shader。Vertex Shader 回傳的第一組資料必須是 gl_Position，後續資料則作為 varyings，由 rasterizer 使用 perspective-correct barycentric coordinates 插值。
Material.fragmentShader() 會將插值後的 varyings、物體顏色和材質參數整理後傳給 Fragment Shader，最後回傳 Vector4 顏色給 renderer。
------------------------------------------------------------------------------
九、操作方式
執行 Processing sketch。
使用左上方的模型按鈕載入 .obj 模型。
在 Hierarchy 中選取物件、Light 或 Camera。
在 Inspector 中調整位置、旋轉與縮放。
選取一般模型後，可調整物體顏色。
選取 Light 後，可調整光源顏色與 intensity。
使用 Material 按鈕依序切換：

PhongMaterial -> DepthMaterial -> FlatMaterial -> GouraudMaterial

切換後可直接比較不同 shading 方法的結果。
------------------------------------------------------------------------------
十、執行結果
Depth Material
<img width="1922" height="1128" alt="螢幕擷取畫面 2026-12-02 222710" src="https://github.com/user-attachments/assets/ff6a8cf2-1b5d-4871-a3ac-646ddf67bcf6" />

Flat Shading
<img width="1940" height="1112" alt="螢幕擷取畫面 2026-12-02 222703" src="https://github.com/user-attachments/assets/7cf489da-0df3-4ae6-b6b6-050b3c6c95d5" />

Gouraud Shading
<img width="1926" height="1106" alt="螢幕擷取畫面 2026-12-02 222706" src="https://github.com/user-attachments/assets/a6c63845-dc94-4f4a-8a91-9cf5b39844be" />

Phong Shading
<img width="1940" height="1120" alt="螢幕擷取畫面 2026-12-02 222658" src="https://github.com/user-attachments/assets/3165f7c8-b389-4b9c-91b5-b5d26b3e090a" />

使用相同模型、相同物體 transform、相同 Camera 與 Light 設定截圖，清楚比較三種 shading 的差異。
------------------------------------------------------------------------------
十一、實作中遇到的問題與處理方式
在setup()程式中必須加入一行 cam_position = new Vector3(0, 0, -10);
否則程式執行會報錯並且當機
------------------------------------------------------------------------------
十二、AI 工具使用說明
本作業使用 Microsoft Copilot 協助：
檢查 barycentric coordinates 與 perspective-correct interpolation 公式
整理 Flat、Gouraud、Phong Shading 的 pipeline 差異
檢查 attribute、uniform 與 varying 的傳遞順序
協助確認 Ambient、Diffuse、Specular 的向量方向與公式
協助撰寫所有作業程式碼
協助撰寫 README 說明
所有程式均依照作業提供的 framework、Vector3、Vector4、Matrix4、Material 與 Shader 介面整合，並由本人實際執行、測試與確認結果。
