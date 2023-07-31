CSS question.
1. Cascading
       - Thuật toán xếp tầng: 

           + important: mặc định

           + specificity: phân cấp các selector: inline -> id -> class -> tagname

           + source order: thằng nào viết sau thằng đó được áp dụng

2. CSS selector ( 5 loại)
        - Simple: sử dụng chọn như id, class, tagname

        - combination ( cho phép chọn phần tử cụ thể hơn)

             vd: div > p: chọn tất cả các thẻ p là con trực tiếp của div
                 div + p : chọn phần tử p là phần tử cùng cấp và nằm ngay sau div
                 div ~ p : chọn tất cả phần tử p cùng cấp và nằm sau div

        - attribute selector ( sử dụng để chọn thuộc tính html)

        - Pseudo element: before, after

        - pseudo class:hover, nth-child, first-child,last-child,...

3. Box model

        - ĐƯợc chia làm 4 thành phần lần lượt là: content > padding > border > margin

4. Box-sizing

        - Box-sizing:content-box
           
            + width = width + padding-left + padding-right + border-left + border-right
            + height = hight + padding-top + padding-button + border-top + border-button

        - box-sizing: border-box
              
            + width va height bao gom ca padding va border



5. Animation

6. inline-block và inline và block

7. Position

8. Căn giữa hoàn hảo

        - positon
            + class cha position:relative

            + class con position: absolute, top:50%, left:50%, transform:translate(-50%, -50%).

9. Các cách chia layout

10. Khác nhau giữa grid và layout

11. SCSS
