#สามารถเปลี่ยนชื่อไฟล์ได้ ตรงคำว่า testapp แต่ละต้องตรงกับด้านล่าง
import streamlit as st

#ตั้งค่าเว็บไซต์
st.set_page_config(
    page_title="SATIONNERY STORE",
    page_icon="✍️"
)

#กำหนดราคาตั๋ว
prices = {
    "สมุดปกอ่อน":100,
    "สมุดปกแข็ง":250,
    "ชุดเครื่องเขียน":400
}

#แสดงหัวข้อเว็บไซต์
st.title("✍️SATIONNERY STORE")
st.write("ระบบจำหน่ายอุกรณ์การเรียนออนไลน์")

st.divider()

#แสดงประเภทสินค้า
st.subheader("ประเภทสินค้า")
col1, col2, col3 = st.columns(3)
with col1:
  st.info("สมุดปกอ่อน")
  st.write("100 บาท")

with col2:
  st.info("สมุดปกแข็ง")
  st.write("250 บาท")

with col3:
  st.info("ชุดเครื่องเขียน")
  st.write("400 บาท")

st.divider()

#แบบฟอร์มสั่งซื้อ
st.subheader("แบบฟอร์มสั่งซื้อ")
name = st.text_input("ชื่อผู้ซื้อ")
ticket = st.selectbox(
    "เลือกประเภทสินค้า",
    ["สมุดปกอ่อน","สมุดปกแข็ง","ชุดเครื่องเขียน"]
)
quantity = st.number_input(
    "จำนวนชิ้น",
    min_value =1,
    max_value =10,
    value =1
)

#คำนวณราคา
price = prices[ticket]
total = price * quantity

st.write("ราคาต่อชิ้น: ",price,"บาท")
st.write("จำนวน: ",quantity,"ชิ้น")
st.subheader(f"ยอดรวม{total:,}บาท")
st.divider()
#การยืนยันคำสั่งซื้อ
if st.button("ยืนยันการสั่งซื้อ"):
  if name == " ":
    st.error("กรุณากรอกชื่อผู้ซื้อ")
  else:
    st.success("สั่งซื้อสำเร็จเรียบร้อยแล้ว!")

    st.subheader("สรุปคำสั่งซื้อ")

    st.write("ชื่อผู้ซื้อ:",name)
    st.write("ประเภทสินค้า:",ticket)
    st.write("จำนวน:",quantity,"ชิ้น")
    st.write("ราคาต่อชิ้น:",price,"บาท")

    st.success(f"ยอดชำระ{total:,}บาท")
st.caption("SATIONNERY STORE")
