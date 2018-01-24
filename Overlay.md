
#判断矩形重合率的方法
#r1矩形1的位置,r2矩形2的位置
def DecideOverlap(r1,r2):
    #x1,y1,width1,heigt1分别为矩形1左端点的横坐标、左端点的纵坐标，宽度、高度
    x1=r1[0]
    y1=r1[1]
    width1=abs(r1[0]-r1[2])
    height1=abs(r1[1]-r1[3])

    # x2,y2,width2,heigt2分别为矩形1左端点的横坐标、左端点的纵坐标，宽度、高度
    x2 = r2[0]
    y2= r2[1]
    width2 = abs(r2[0] - r2[2])
    height2 = abs(r2[1] - r2[3])

    endx = max(x1 + width1, x2 + width2);
    startx = min(x1, x2);
    width = width1 + width2 - (endx - startx);

    endy = max(y1 + height1, y2 + height2);
    starty = min(y1, y2);
    height = height1 + height2 - (endy - starty);

    if (width <= 0 or height <= 0):
        return 0.0
    else:
        Area = width * height;
        Area1 = width1 * height1;
        Area2 = width2 * height2;
        ratio = Area / (Area1 + Area2 - Area);
        return ratio

if __name__=="__main__":
    r1=(0,0,10,10)
    r2=(0,0,11,11)
    print(DecideOverlap(r1,r2))