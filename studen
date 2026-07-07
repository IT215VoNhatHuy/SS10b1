from model import ProductCreate, ProductModel
from sqlalchemy.orm import Session
from fastapi import HTTPException, status

def create_pro(db: Session, product: ProductCreate):
    try:
        new_product = ProductModel(
            sku= product.sku,
            name= product.name,
            price= product.price
        )
        db.add(new_product)
        db.commit()
        db.refresh(new_product)
        return {
            "status_code": status.HTTP_201_CREATED,
            "message": "THÊM THÀNH CÔNG!"
        }
    except Exception as e:
        db.rollback()
        raise HTTPException (
            status_code= status.HTTP_400_BAD_REQUEST,
            detail= {
                "message": "KHÔNG THỂ THÊM SẢN PHẨM MỚI!"
            }
        )