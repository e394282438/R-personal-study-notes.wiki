[2 Data visualization](https://r4ds.hadley.nz/data-visualize.html)  
**2.1.1 Prerequisites**  
`library(tidyverse)`  
`library(palmerpenguins)`  
**2.2 Qusetion**  
The relationship between two variables, for example: Do penguins with longer flippers weigh more or less than penguins with shorter flippers? What does the relationship between flipper length and body mass look like? Is it positive? Negative? Linear? Nonlinear? Does the relationship vary by the species of the penguin? And how about by the island where the penguin lives.   
#> 明确想分析的科学问题，以企鹅数据集为例，flippers_length和weigh之间是什么关系？正相关？负相关？线性？非线性？与企鹅品种有关吗？与它们生活的岛屿有关吗？  
**2.2.1 Data view**  
Use penguins data frame as an example. 
Run `penguins`, in this data frame variables are in the columns and obvervations are in the rows.  
#> 直接运行`penguins`, 列为变量，行为观测值。  
#> A tibble: 344 × 8  
#>   species island  bill_…¹ bill_…² flipp…³ body_…⁴ sex    
#>   <fct>   <fct>     <dbl>   <dbl>   <int>   <int> <fct>  
#> 1 Adelie  Torger…    39.1    18.7     181    3750 male   
#> 2 Adelie  Torger…    39.5    17.4     186    3800 fema…  
#> 3 Adelie  Torger…    40.3    18       195    3250 fema…  
#> 4 Adelie  Torger…    NA      NA        NA      NA NA     
#> 5 Adelie  Torger…    36.7    19.3     193    3450 fema…  
#> 6 Adelie  Torger…    39.3    20.6     190    3650 male   
#> 7 Adelie  Torger…    38.9    17.8     181    3625 fema…  
#> 8 Adelie  Torger…    39.2    19.6     195    4675 male   
#> 9 Adelie  Torger…    34.1    18.1     193    3475 NA     
#>10 Adelie  Torger…    42      20.2     190    4250 NA     
#> … with 334 more rows, 1 more variable: year <int>,  
#>   and abbreviated variable names ¹​bill_length_mm,  
#>   ²​bill_depth_mm, ³​flipper_length_mm, ⁴​body_mass_g  
#> ℹ Use `print(n = ...)` to see more rows, and `colnames()` to see all variable names  
Run `glimpse(penguins)`, see all variables and the first few observations of each variable.   
#> 运行`glimpse(penguins)`, 第一列显示出全部8个变量，后面是前几个观测值的预览。  
#> Rows: 344  
#> Columns: 8  
#> $ species           <fct> Adelie, Adelie, Adelie, Adel…  
#> $ island            <fct> Torgersen, Torgersen, Torger…  
#> $ bill_length_mm    <dbl> 39.1, 39.5, 40.3, NA, 36.7, …  
#> $ bill_depth_mm     <dbl> 18.7, 17.4, 18.0, NA, 19.3, …  
#> $ flipper_length_mm <int> 181, 186, 195, NA, 193, 190,…  
#> $ body_mass_g       <int> 3750, 3800, 3250, NA, 3450, …  
#> $ sex               <fct> male, female, female, NA, fe…  
#> $ year              <int> 2007, 2007, 2007, 2007, 2007…  
In RStudio, run `View(penguins)` to open an interactive data viewer.
#> 在RStudio种，运行`View(penguins)`, 列出全部数据。  
![1](https://user-images.githubusercontent.com/120448436/211128772-061c3d16-95bc-4bd5-8597-873fde8b1762.png)  
**2.2.3 Creating a ggplot layer-by-layer**  
With ggplot2, we begin a plot with the funcition `ggplot()`, defining a plot object that we then add layers to.  
2.2.3.1 The dataset to be used  
`ggplot(data = penguins)`  
#> 选择数据集  
It creates an empty graph like an empty canvas.  
![image](https://user-images.githubusercontent.com/120448436/211128912-3d457c59-98b3-4c99-a4dd-13028c5ddae4.png)  
2.2.3.2 aesthetics  
#> 定义坐标轴  
The `mapping` argument of the `ggplot()` function defines how variables in the dataset are mapped to visual properties of the plot. The mapping argument is always paired with the [aes()](https://ggplot2.tidyverse.org/reference/aes.html) function, and the x and y arguments of [aes()](https://ggplot2.tidyverse.org/reference/aes.html) specify which variables to map to the x and y axes. For now, we will only map flipper length to the x aesthetic and body mass to the y aesthetic. ggplot2 looks for the mapped variables in the data argument, in this case, penguins.
`ggplot(data = penguins, mapping = aes(x=flipper_length_mm))`  
#> 定义x轴  
![1](https://user-images.githubusercontent.com/120448436/211129181-82fcda0d-cebd-458c-9cc1-6b7ce027dcbb.png)  
`ggplot(data = penguins, mapping = aes(x=flipper_length_mm,y=body_mass_g))`  
#> 定义x轴和y轴  
![image](https://user-images.githubusercontent.com/120448436/211129203-0172c777-7c82-4ab6-ac57-19b080520f92.png)  
2.2.3.3 geom  
#> 选择图表类型  
In ggplot2, use `geom_` to choose geometric objects. For example, bar charts use bar geoms ([geom_bar()](https://ggplot2.tidyverse.org/reference/geom_bar.html)), line charts use line geoms ([geom_line()](https://ggplot2.tidyverse.org/reference/geom_path.html)), boxplots use boxplot geoms ([geom_boxplot()](https://ggplot2.tidyverse.org/reference/geom_boxplot.html)), and so on. Scatterplots break the trend; they use the point geom: [geom_point()](https://ggplot2.tidyverse.org/reference/geom_point.html).  
#> 条形图`geom_bar()`，线型图`geom_line()`，箱型图`geom_boxpolt()`，散点图`geom_point()`  
`ggplot(data = penguins,mapping = aes(x = flipper_length_mm, y = body_mass_g)) + geom_point()`  
#> Warning message:  
#> Removed 2 rows containing missing values (`geom_point()`).   
![image](https://user-images.githubusercontent.com/120448436/211129851-fa49df7e-871b-413c-90da-9659ddeabb19.png)  
#> Removed 2 rows containing missing values (`geom_point()`). 是因为数据集中缺少两只企鹅的体重和脚蹼长度值（NA），可通过下述方法调取缺失值，“缺失值同样重要”：  
`penguins |> select(species, flipper_length_mm, body_mass_g) |> filter(is.na(body_mass_g) | is.na(flipper_length_mm))`    
#> # A tibble: 2 × 3   
#>   species flipper_length_mm body_mass_g  
#>   <fct>               <int>       <int>  
#> 1 Adelie                 NA          NA  
#> 2 Gentoo                 NA          NA    
**2.2.4 Adding aesthetics and layers**   
Let’s incorporate species into our plot and see if this reveals any additional insights into the apparent relationship between flipper length and body mass. We will do this by representing species with different colored points.  
“in the aesthetic mapping, inside of [aes()](https://ggplot2.tidyverse.org/reference/aes.html)”  
#> 用颜色区分品种，  
`ggplot(data = penguins,mapping = aes(x = flipper_length_mm, y = body_mass_g, color = species)) + geom_point()`  
![1](https://user-images.githubusercontent.com/120448436/211132026-a155b5c8-9c7c-4027-bb25-51562a06bf15.png)  
Adding a smooth curve  
#> `geom_smooth()` 添加平滑趋势线  
`ggplot(data = penguins,mapping = aes(x = flipper_length_mm, y = body_mass_g, color = species)) + geom_point() + geom_smooth()`  
![image](https://user-images.githubusercontent.com/120448436/211132508-16be6a87-ba3f-4029-8f0b-231e08f246ba.png)  
#> 但是这里趋势线也是按照物种分类的，而不是全部数据整体的趋势。这是由于颜色分类是在全局层面上定义的。如果仅为`geom_point()`指定`color = species`，结果如下：
`ggplot(data = penguins,mapping = aes(x = flipper_length_mm, y = body_mass_g)) + geom_point(mapping = aes(color = species)) + geom_smooth()`  
![image](https://user-images.githubusercontent.com/120448436/211132673-e8788002-1c57-4e08-982a-ba3a8986f0ce.png)  
Adding shape aesthetic
`ggplot(data = penguins,mapping = aes(x = flipper_length_mm, y = body_mass_g)) + geom_point(mapping = aes(color = species, shape = species)) + geom_smooth()`   
![image](https://user-images.githubusercontent.com/120448436/211132795-7e142db1-a633-4cca-92b2-744739668ce3.png)  
labels  
Using `labs()` function in a new layer.  
`ggplot(data = penguins,mapping = aes(x = flipper_length_mm, y = body_mass_g)) + geom_point(mapping = aes(color = species, shape = species)) + geom_smooth() + labs(title = "Bosy mass and flipper length", subtitle = "Dimensions for Adelie, Chinstrap, and Gentoo Penguins", x = "Flipper length (mm)", y = "Body mass (g)", color = "Species", shape = "Species")`  
![image](https://user-images.githubusercontent.com/120448436/211133132-72cb798d-dd6a-48fb-ab88-96f9ac6beb95.png)  
**2.2.5 Exercises**  
1. 344 rows, 8 columns  
2. a number denoting bill depth (millimeters)  
3. `ggplot(data = penguins,mapping = aes(x = bill_depth_mm, y = bill_length_mm)) + geom_point()`     
![image](https://user-images.githubusercontent.com/120448436/211133353-f7c9f3f4-4142-4b10-8565-7bedbed04f11.png)   
4. `ggplot(data = penguins,mapping = aes(x = species, y = bill_depth_mm)) + geom_point()`   
![image](https://user-images.githubusercontent.com/120448436/211133487-b8dd87ea-0a6a-4f0e-bd8f-c11b1b9a73cf.png)   
5. missing aesthetics: x and y  
6. na.rm If FALSE, the default, missing values are removed with a warning. If TRUE, missing values are silently removed.  
`ggplot(data = penguins,mapping = aes(x = bill_depth_mm, y = bill_length_mm)) + geom_point(na.rm = TRUE)`         
![image](https://user-images.githubusercontent.com/120448436/211133974-3368b7a6-487c-437b-81a8-6fc97ba7cf3b.png)    
7. `ggplot(data = penguins,mapping = aes(x = bill_depth_mm, y = bill_length_mm)) + geom_point(na.rm = TRUE) + labs(title = "Data come from the palmerpenguins package.")`    
![image](https://user-images.githubusercontent.com/120448436/211134048-d0f165b3-1102-471f-ba87-489c21eeb4cd.png)    
8. `ggplot(data = penguins,mapping = aes(x = flipper_length_mm, y = body_mass_g)) + geom_point(mapping = aes(color = bill_depth_mm)) + geom_smooth()`   
![image](https://user-images.githubusercontent.com/120448436/211135055-6d8d8bbf-5fcf-4a63-b24a-7fe937ce7a68.png)   
9. se Display confidence interval around smooth? (TRUE by default, see level to control.)   
![image](https://user-images.githubusercontent.com/120448436/211135201-86583f61-bfdb-4585-9fc9-d7c39bc629b4.png)   
10. same graph with different conciseness   
![image](https://user-images.githubusercontent.com/120448436/211135230-00101506-d56f-407c-b2e7-6223fa0edbb9.png)   
![image](https://user-images.githubusercontent.com/120448436/211135248-020505e1-0038-4a37-8a04-b1931e9de30a.png)   
**2.3 ggplot2 calls**  
#> 语法的简洁化  
`ggplot(data = penguins, mapping = aes(x = flipper_length_mm, y = body_mass_g)) + geom_point()`  
`ggplot(penguins, aes(x = flipper_length_mm, y = body_mass_g)) + geom_point()`  
`penguins |> ggplot(aes(x = flipper_length_mm, y = body_mass_g)) + geom_point()`  
**2.4 Visualizing distributions**  
How you visualize the distribution of a variable depends on the type of variable: categorical or numerical.  
#> 根据变量的类型（分类或数字）来选择可视化变量的分布类型（图表类型）  
**2.4.1 A categorical variable**  
#> 一个变量的绘图方式
bar chart  
#> 分类变量可以选择条形图（柱状图）  
`ggplot(penguins, aes(x = species)) + geom_bar()`  
![image](https://user-images.githubusercontent.com/120448436/211138742-360ba691-125a-4238-9e59-a764466ae5bb.png)  
`ggplot(penguins, aes(x = fct_infreq(species))) + geom_bar()`  
#> 柱状图中，最好对变量按一定顺序重新排序，这涉及到dealing with factors，即本示例中的`fct_infreq()`  
![image](https://user-images.githubusercontent.com/120448436/211138806-5e12649f-185b-4591-a2c5-edad2a4897a4.png)  
**2.4.2 A numerical variable**  
A variable is numerical if it can take any of an infinite set of ordered values. Numbers and date-times are two examples of continuous variables. To visualize the distribution of a continuous variable, you can use a histogram or a density plot.    
#> 使用直方图`geom_histogram()`或密度图`geom_density()`来描述连续变量    
`ggplot(penguins, aes(x = body_mass_g)) + geom_histogram(binwidth = 200)`   
#> 通过调节binwidth内的参数，可以调整柱状图的区间范围     
![image](https://user-images.githubusercontent.com/120448436/211139088-876e60f9-3fda-4c91-a9b3-adaf5c2b8a66.png)   
`ggplot(penguins, aes(x = body_mass_g)) + geom_density()`  
![image](https://user-images.githubusercontent.com/120448436/211139111-ee3baf9d-07ff-464d-b0b5-62d65cab2c44.png)   
`penguins |> count(cut_width(body_mass_g, 200))`  
#> 可获得区间范围    
#> # A tibble: 19 × 2   
#>    `cut_width(body_mass_g, 200)`     n   
#>    <fct>                         <int>   
#>  1 [2.7e+03,2.9e+03]                 7   
#>  2 (2.9e+03,3.1e+03]                10   
#>  3 (3.1e+03,3.3e+03]                23   
#>  4 (3.3e+03,3.5e+03]                38   
#>  5 (3.5e+03,3.7e+03]                39   
#>  6 (3.7e+03,3.9e+03]                37   
#>  7 (3.9e+03,4.1e+03]                28   
#>  8 (4.1e+03,4.3e+03]                25   
#>  9 (4.3e+03,4.5e+03]                20   
#> 10 (4.5e+03,4.7e+03]                22   
#> 11 (4.7e+03,4.9e+03]                21   
#> 12 (4.9e+03,5.1e+03]                17   
#> 13 (5.1e+03,5.3e+03]                13   
#> 14 (5.3e+03,5.5e+03]                14   
#> 15 (5.5e+03,5.7e+03]                16   
#> 16 (5.7e+03,5.9e+03]                 6   
#> 17 (5.9e+03,6.1e+03]                 5   
#> 18 (6.1e+03,6.3e+03]                 1    
#> 19 NA                                2     
**2.4.3 Exercises**   
1. `ggplot(penguins,aes(y = species)) + geom_bar()`  
![image](https://user-images.githubusercontent.com/120448436/211139384-e59cdde6-1215-4399-a68f-2d9c6098f301.png)   
`ggplot(penguins, aes(y = fct_infreq(species))) + geom_bar()`   
![image](https://user-images.githubusercontent.com/120448436/211139407-91da564d-959e-45e1-b7a6-500168ee0ea1.png)   
2. `ggplot(penguins, aes(x = species)) + geom_bar(color = "red")`   
![image](https://user-images.githubusercontent.com/120448436/211139485-85c342ea-b7c6-4aca-b0e2-280d6b148eef.png)   
`ggplot(penguins, aes(x = species)) + geom_bar(fill = "red")`  
![image](https://user-images.githubusercontent.com/120448436/211139519-cdc4d137-56bc-49aa-9803-0bc0fb88b73c.png)    
3. bins: Number of bins. Overridden by binwidth. Defaults to 30.   
4. `ggplot(diamonds,aes(x = carat)) + geom_histogram(binwidth = 0.02)`  
![image](https://user-images.githubusercontent.com/120448436/211139831-d825872d-867b-4626-853b-755fb193e2cc.png)   
**2.5 Visualizing relationships**  
#> 两个变量之间关系的绘图方式  
**2.5.1 A numerical and a categorical variable**   
boxplot   
#> 需要注意箱型图中的点、线的意义   
`ggplot(penguins,aes(x = species, y = body_mass_g)) + geom_boxplot()`   
![image](https://user-images.githubusercontent.com/120448436/211140390-cd854a46-f1d5-4152-9d6f-d1a7034756d9.png)   
`geom_freqpoly()`  
#> 频率多边形，与geom_histogram()执行相同的计算，但使用线条来显示结果。当不同组的数据有重叠时比柱形图更清晰。   
`ggplot(penguins, aes(x = body_mass_g, color = species)) + geom_freqpoly(binwidth = 200, linewidth = 0.75)`   
#> 此处还使用了线宽`linewidth`参数，可以使图形更清晰   
![image](https://user-images.githubusercontent.com/120448436/211140530-28991c18-33a7-4c3b-a6ab-fcbc29e801e8.png)   
`ggplot(penguins, aes(x = body_mass_g, color = species, fill = species)) + geom_density(alpha = 0.5)`   
#> appha表示透明度，此处设置为0.5   
![image](https://user-images.githubusercontent.com/120448436/211140635-2a248920-2a52-4622-8834-dd980d4cc298.png)   
Note the terminology we have used here:   
We map variables to aesthetics if we want the visual attribute represented by that aesthetic to vary based on the values of that variable.   
Otherwise, we set the value of an aesthetic.   
#> 这里没完全看懂     
**2.5.2 Two categorical variables**    
#> 两个分类变量也可以用分段条形图来描述。但是需要线将数据按x变量和堆叠的fill变量进行划分。   
`ggplot(penguins, aes(x = island, fill = species)) + geom_bar()`   
![image](https://user-images.githubusercontent.com/120448436/211141500-0ca09960-3fa6-4509-87fb-47d8fb24b6c8.png)    
`ggplot(penguins, aes(x = island, fill = species)) + geom_bar(position = "fill")` 
#> 注意`position = "fill" `的应用
![image](https://user-images.githubusercontent.com/120448436/211141534-5f8e2ff3-75a9-4b9e-84a6-f3ec177b1c74.png)   
**2.5.3 Two numerical variables**   
geom_point()
#> 散点图geom_point()和平滑曲线geom_smooth()，散点图可能是最常用的可视化两个变量关系的图   
**2.5.4 Three or more variables**   
#> 向两个变量的图中增加第三个变量的方法：颜色，形状   
`ggplot(penguins, aes(x = flipper_length_mm, y = body_mass_g)) + geom_point(aes(color = species, shape = island))`    
![image](https://user-images.githubusercontent.com/120448436/211141755-874e04f2-35c9-466f-a5ef-6a90cba3aac5.png)    
#> 然而，在图中添加太多映射会使图片混乱且难以理解。另一种分类变量特别有用的方法是将图拆分为分面，每个分面显示一个数据子集的子图。   
To facet your plot by a single variable, use [facet_wrap()](https://ggplot2.tidyverse.org/reference/facet_wrap.html). The first argument of [facet_wrap()](https://ggplot2.tidyverse.org/reference/facet_wrap.html) is a formula[2](https://r4ds.hadley.nz/data-visualize.html#fn2), which you create with ~ followed by a variable name. The variable that you pass to [facet_wrap()](https://ggplot2.tidyverse.org/reference/facet_wrap.html) should be categorical.   
#> 使用`facet_wrap()`函数，使用~和变量名称创建该函数，该变量应该是分类变量   
`ggplot(penguins, aes(x = flipper_length_mm, y = body_mass_g)) + geom_point(aes(color = species, shape = species)) + facet_wrap(~island)`   
![image](https://user-images.githubusercontent.com/120448436/211142053-cd48aee7-258f-4042-b1e8-e672d9b3fa0d.png)   
**2.5.5 Exercises**      
1. `?mpg`：   
#> 可以通过绘图时的一些warning提醒来区分离散值和连续值，如`size` 参数不推荐使用离散值去定义，就会有提醒  
categorical：manufacturer, model, trans, drv, fl, class   
continuous： year, cty, hwy, displ, cyl   
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(size = model))`   
#> Warning message:   
#> Using size for a discrete variable is not advised.    
2.   
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point()`     
![image](https://user-images.githubusercontent.com/120448436/211142433-eb5e2ca4-72dc-4e4b-b69f-8cbff143d9ab.png)     
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(color = class))`    
![image](https://user-images.githubusercontent.com/120448436/211142530-f0afeecc-ed38-40f7-9f12-89d858fec079.png)     
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(size = cyl))`    
![image](https://user-images.githubusercontent.com/120448436/211142825-c5282358-559b-4484-ab27-24330f5ddd25.png)    
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(color = class, size = cyl))`    
![image](https://user-images.githubusercontent.com/120448436/211142878-3175b337-ee0a-4b85-a1a1-5d530f345db2.png)     
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(color = class, size = cyl,shape = fl))`   
![image](https://user-images.githubusercontent.com/120448436/211142905-0d5d7690-bf6f-4af9-8da5-2d3b643147ae.png)    
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(color = cty, size = cyl,shape = fl))`   
![image](https://user-images.githubusercontent.com/120448436/211142995-4cbda1ef-9b49-4243-8fc3-8e04e5eee134.png)    
#> 离散变量不建议使用`size`参数   
3.
#> 散点图里没有线宽`linewidth`这个参数    
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(linewidth = class))`     
#> Warning messages:    
#> 1: In geom_point(mapping = aes(linewidth = class)) :   
#>   Ignoring unknown aesthetics: linewidth    
#> 2: Using linewidth for a discrete variable is not advised.    
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(linewidth = cty))`   
#> Warning message:    
#> In geom_point(mapping = aes(linewidth = cty)) :     
#>   Ignoring unknown aesthetics: linewidth     
4. 
`ggplot(mpg, aes(x = hwy, y = displ)) + geom_point(mapping = aes(color = fl, size = fl,shape = fl))`    
![image](https://user-images.githubusercontent.com/120448436/211143284-4319640d-3ffa-43f5-acd1-f14a3efddd0d.png)    
5.yes   
`ggplot(penguins, aes(x = bill_depth_mm, y = bill_length_mm)) + geom_point(mapping = aes(color = species))`    
![image](https://user-images.githubusercontent.com/120448436/211143376-119ffcba-53da-4c4b-9565-551770449ba0.png)    
6.
`ggplot(penguins, aes(x = bill_depth_mm, y = bill_length_mm, color = species,shape = species)) + geom_point() + labs(color = "Species", shape = "Species")`   
#> 因为在使用`labs`定义图例时用的是"Species"，与变量名称"species"首字母大小写不同，统一变量名命名即可合并图例        
![image](https://user-images.githubusercontent.com/120448436/211143552-f80e7fc5-66a0-41c8-a1ba-ccbdd51762a9.png)    
**2.6 Saving your plots**     
#> 使用`ggsave()`可将图像导出     
`ggsave(filename = "my-plot.png")`      
**2.6.1 Exercises**   
1.geom_point   
2.ggsave(filename = "my-plot.pdf")


