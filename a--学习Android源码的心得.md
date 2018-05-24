1、如果在一个类中查找某方法，发现不存在，请往父类中查看试试
举例：在AlertDialog 查找，发现没有show()方法，所以请前往父类（Dialog）中查找
    
     public AlertDialog show() {
            final AlertDialog dialog = create();
            dialog.show();
            return dialog;
        }