async function addBorrow() {
    const item = document.getElementById("item").value.trim();
    const borrower = document.getElementById("borrower").value.trim();

    const itemError = document.getElementById("itemError");
    const borrowerError = document.getElementById("borrowerError");

    itemError.textContent = "";
    borrowerError.textContent = "";

    let valid = true;

    if (!item) {
        itemError.textContent = "กรุณากรอกของที่ยืม";
        valid = false;
    }

    if (!borrower) {
        borrowerError.textContent = "กรุณากรอกชื่อผู้ยืม";
        valid = false;
    }

    if (!valid) return;

    const { error } = await supabase
        .from("borrow")
        .insert([
            {
                item: item,
                borrower: borrower,
                status: "ยืมอยู่"
            }
        ]);

    if (error) {
        alert("บันทึกข้อมูลไม่สำเร็จ: " + error.message);
        return;
    }

    document.getElementById("item").value = "";
    document.getElementById("borrower").value = "";

    alert("บันทึกข้อมูลสำเร็จ");

    await loadBorrow();
}
