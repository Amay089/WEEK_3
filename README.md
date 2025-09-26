import streamlit as st
import hashlib
import time

# Block and blockchain model
class Block:
    def __init__(self, index, timestamp, certificate_data, previous_hash):
        self.index = index
        self.timestamp = timestamp
        self.certificate_data = certificate_data  # dict: {'name': ..., 'course': ...}
        self.previous_hash = previous_hash
        self.hash = self.compute_hash()

    def compute_hash(self):
        block_content = str(self.index) + str(self.timestamp) + str(self.certificate_data) + str(self.previous_hash)
        return hashlib.sha256(block_content.encode()).hexdigest()

class Blockchain:
    def __init__(self):
        self.chain = []
        self.create_genesis_block()

    def create_genesis_block(self):
        genesis_block = Block(0, time.time(), {'name': 'Genesis', 'course': 'Genesis'}, "0")
        self.chain.append(genesis_block)

    def add_block(self, certificate_data):
        last_block = self.chain[-1]
        new_block = Block(len(self.chain), time.time(), certificate_data, last_block.hash)
        self.chain.append(new_block)

    def verify_certificate(self, name, course):
        for block in self.chain[1:]:  # Skip genesis block
            if block.certificate_data['name'] == name and block.certificate_data['course'] == course:
                return True, block
        return False, None

blockchain = Blockchain()

# Streamlit UI
st.title("Blockchain-Based Student Certificate Verification")
st.write("Issue new certificates to students and verify them using a tamper-proof blockchain ledger.")

tab1, tab2 = st.tabs(["Issue Certificate", "Verify Certificate"])

with tab1:
    st.subheader("Issue a New Certificate")
    student_name = st.text_input("Student Name")
    course_name = st.text_input("Course Name")
    if st.button("Issue Certificate"):
        if student_name and course_name:
            blockchain.add_block({'name': student_name, 'course': course_name})
            st.success(f"Certificate issued for {student_name} ({course_name})")
        else:
            st.error("Please provide both name and course.")

with tab2:
    st.subheader("Verify a Certificate")
    v_name = st.text_input("Enter Student Name to Verify")
    v_course = st.text_input("Enter Course Name to Verify")
    if st.button("Verify Certificate"):
        result, block = blockchain.verify_certificate(v_name, v_course)
        if result:
            st.success("Certificate Verified: Valid and Authentic!")
            st.json({"Block Index": block.index, "Timestamp": block.timestamp, "Certificate Data": block.certificate_data, "Block Hash": block.hash})
        else:
            st.error("Certificate Not Found / Invalid.")

st.markdown("---")
st.subheader("Blockchain Ledger (All Blocks)")
for block in blockchain.chain:
    st.write(f"Block #{block.index}:")
    st.json({"Timestamp": block.timestamp, "Certificate Data": block.certificate_data, "Hash": block.hash, "Prev Hash": block.previous_hash})
