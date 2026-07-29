import streamlit as st

from datetime import datetime, timedelta

import json, os

 

st.set_page_config(layout="wide")

 

CUTTERS_FILE = "cutters.json"

TYPE_FILE = "types.json"

SETTINGS_FILE = "settings.json"

 

STATUS_MAP = {

    "Ready to be used": "🟢",

    "In use": "🔵",

    "Requires Re-grind": "🟡",

    "Away to be Re-coated": "🟣"

}

 

# =========================

# LOAD / SAVE

# =========================

def load_data():

    cutters, types = [], []

 

    if os.path.exists(CUTTERS_FILE):

        with open(CUTTERS_FILE) as f:

            cutters = json.load(f)

        for c in cutters:

            try:

                c["date"] = datetime.strptime(c["date"], "%Y-%m-%d").date()

            except:

                c["date"] = datetime.today().date()

 

    if os.path.exists(TYPE_FILE):

        with open(TYPE_FILE) as f:

            types = json.load(f)

 

    return cutters, types

 

def save_cutters():

    out = []

    for c in st.session_state.cutters:

        out.append({**c, "date": c["date"].strftime("%Y-%m-%d")})

    with open(CUTTERS_FILE, "w") as f:

        json.dump(out, f)

 

def load_settings():

 

    defaults = {

        "lead": 0,

        "total_re": 0,

        "recoat": 0,

        "hours_per_part": 0.33,

        "hours_per_regrind": 21.45,

        "regrind_time": 0,

        "parts_per_month": 0,

        "min_stock": 0

    }

 

    if os.path.exists(SETTINGS_FILE):

        with open(SETTINGS_FILE) as f:

            settings = json.load(f)

    else:

        settings = {}

 

    for t in st.session_state.types:

        name = t["name"]

 

        if name not in settings:

            settings[name] = defaults.copy()

        else:

            for k, v in defaults.items():

                if k not in settings[name]:

                    settings[name][k] = v

 

    return settings

 

def save_settings():

    with open(SETTINGS_FILE, "w") as f:

        json.dump(st.session_state.settings, f)

 

# =========================

# CALC (IMPROVED)

# =========================

def calc(date, t, re):

    s = st.session_state.settings.get(t["name"], {})

 

    total_re = s.get("total_re", 0)

    hpr = s.get("hours_per_regrind", 21.45)

    hpp = s.get("hours_per_part", 0.33)

    ppm = s.get("parts_per_month", 0)

    lead = s.get("lead", 0)

 

    if ppm == 0:

        return date, date

 

    remaining_regrinds = max(total_re - re, 0)  # ✅ FIX

    remaining = hpr * remaining_regrinds

    weekly = (ppm * hpp) / 4.33

 

    eol = date + timedelta(weeks=remaining / weekly)

    arrival = date + timedelta(weeks=lead)

 

    return eol, arrival

 

def warn(eol, arrival):

    if arrival > eol:

        return "🔴", "ORDER NOW – RISK"

    elif (eol - arrival).days < 14:

        return "🟡", "LOW BUFFER"

    return "🟢", "OK"

 

# =========================

# INIT

# =========================

if "loaded" not in st.session_state:

    cutters, types = load_data()

    st.session_state.cutters = cutters

    st.session_state.types = types

    st.session_state.selected = None

    st.session_state.edit_mode = False

    st.session_state.loaded = True

 

if "settings" not in st.session_state:

    st.session_state.settings = load_settings()

    save_settings()

 

# =========================

# UI

# =========================

st.title("Phoenix Tool System V7.4.0")

 

tab1, tab2, tab3, tab4 = st.tabs([

    "📊 Library",

    "➕ Add Cutter",

    "⚙️ Cutter Types",

    "⚙️ Settings"

])

 

# =========================

# TAB 1: LIBRARY

# =========================

with tab1:

 

    col_main, col_side = st.columns([3,1])

 

    # ===== LEFT TABLE =====

    with col_main:

 

        headers = ["Life","Status","Type","Serial","Stock","Order","EOL"]

        for col, h in zip(st.columns(len(headers)), headers):

            col.markdown(f"**{h}**")

 

        counts = {}

        for c in st.session_state.cutters:

            if c["status"] in ["Ready to be used", "In use"]:

                counts[c["type"]] = counts.get(c["type"], 0) + 1

 

        for i, c in enumerate(st.session_state.cutters):

 

            s = st.session_state.settings.get(c["type"], {})

            t = {"name": c["type"]}

 

            eol, arr = calc(c["date"], t, c["current_re"])

            icon, msg = warn(eol, arr)

 

            stock = counts.get(c["type"], 0)

            min_stock = s.get("min_stock", 0)

            order = max(min_stock - stock, 0)

 

            # ✅ IMPROVED COLOUR LOGIC

            if i == st.session_state.selected:

                bg = "#cce5ff"

            elif stock < min_stock:

                bg = "#ffcccc"

            elif stock == min_stock:

                bg = "#fff3cd"

            else:

                bg = "#ffffff"

 

            row = st.columns(len(headers))

 

            for col in row:

                col.markdown(f"<div style='background:{bg}; padding:4px;'>", True)

 

            row[0].write(f"{icon} {msg}")

            row[1].write(f"{STATUS_MAP[c['status']]} {c['status']}")

            row[2].write(c["type"])

 

            if row[3].button(c["serial"], key=f"sel_{i}"):

                st.session_state.selected = i

 

            row[4].write(f"{stock}/{min_stock}")

            row[5].write(order)

            row[6].write(eol.strftime("%d/%m/%Y"))

 

            for col in row:

                col.markdown("</div>", True)

 

    # ===== SIDE PANEL =====

    with col_side:

 

        st.subheader("Cutter Panel")

 

        if st.session_state.selected is None:

            st.info("Select a cutter")

 

        else:

            c = st.session_state.cutters[st.session_state.selected]

            s = st.session_state.settings.get(c["type"], {})

 

            stock = sum(

                1 for x in st.session_state.cutters

                if x["type"] == c["type"] and x["status"] in ["Ready to be used", "In use"]

            )

            min_stock = s.get("min_stock", 0)

 

            st.markdown(f"### {c['serial']}")

            st.caption(c["type"])

 

            # ✅ STOCK INFO

            st.caption(f"Stock: {stock} / {min_stock}")

 

            # ✅ WARNING

            if s.get("parts_per_month", 0) == 0:

                st.warning("Parts/month = 0 → tool life cannot be calculated")

 

            colA, colB = st.columns(2)

 

            if colA.button("✏️ Edit"):

                st.session_state.edit_mode = True

 

            if colB.button("🗑️ Delete"):

                st.session_state.cutters.pop(st.session_state.selected)

                save_cutters()

                st.session_state.selected = None

                st.session_state.edit_mode = False

                st.rerun()

 

            st.markdown("---")

 

            if st.session_state.edit_mode:

 

                date = st.date_input("Date", c["date"])

                re = st.number_input("Regrind", value=c["current_re"], step=1, format="%d")

 

                status = st.selectbox(

                    "Status",

                    list(STATUS_MAP.keys()),

                    index=list(STATUS_MAP.keys()).index(c["status"])

                )

 

                col_save, col_cancel = st.columns(2)

 

                if col_save.button("✅ Save"):

                    c["date"] = date

                    c["current_re"] = re

                    c["status"] = status

                    save_cutters()

                    st.session_state.edit_mode = False

                    st.rerun()

 

                if col_cancel.button("❌ Cancel"):

                    st.session_state.edit_mode = False

                    st.rerun()

 

            if st.button("Close"):

                st.session_state.selected = None

                st.session_state.edit_mode = False

                st.rerun()

 

# =========================

# TAB 2: ADD CUTTER

# =========================

with tab2:

 

    types = [t["name"] for t in st.session_state.types]

 

    if types:

        with st.form("add_form"):

            serial = st.text_input("Serial")

            ctype = st.selectbox("Type", types)

            date = st.date_input("Date")

            re = st.number_input("Regrind", 0, step=1, format="%d")

            status = st.selectbox("Status", list(STATUS_MAP))

 

            if st.form_submit_button("Add"):

                if serial:

                    st.session_state.cutters.append({

                        "serial": serial,

                        "type": ctype,

                        "date": date,

                        "current_re": re,

                        "status": status

                    })

                    save_cutters()

                    st.rerun()

 

# =========================

# TAB 3: TYPES

# =========================

with tab3:

 

    with st.form("types_form"):

        name = st.text_input("New Type")

 

        if st.form_submit_button("Add"):

            if name:

                st.session_state.types.append({"name": name})

 

                defaults = {

                    "lead": 0,

                    "total_re": 0,

                    "recoat": 0,

                    "hours_per_part": 0.33,

                    "hours_per_regrind": 21.45,

                    "regrind_time": 0,

                    "parts_per_month": 0,

                    "min_stock": 0

                }

 

                st.session_state.settings[name] = defaults.copy()

                save_settings()

                st.rerun()

 

# =========================

# TAB 4: SETTINGS

# =========================

with tab4:

 

    st.caption("Defaults are adjustable — these are starting values, not minimum limits")

 

    if st.session_state.types:

 

        names = [t["name"] for t in st.session_state.types]

        sel = st.selectbox("Type", names)

 

        if sel not in st.session_state.settings:

            st.session_state.settings[sel] = {

                "lead": 0,

                "total_re": 0,

                "recoat": 0,

                "hours_per_part": 0.33,

                "hours_per_regrind": 21.45,

                "regrind_time": 0,

                "parts_per_month": 0,

                "min_stock": 0

            }

            save_settings()

 

        s = st.session_state.settings[sel]

 

        with st.form("settings_form"):

 

            col1, col2 = st.columns(2)

 

            with col1:

                lead = st.number_input("Lead time (weeks)", value=s["lead"], min_value=0)

                total = st.number_input("Total Regrinds", value=s["total_re"], min_value=0)

                parts = st.number_input("Parts/month", value=s["parts_per_month"], min_value=0)

                min_s = st.number_input("Min Stock", value=s["min_stock"], min_value=0)

 

            with col2:

                recoat = st.number_input("Recoat (weeks)", value=s["recoat"], min_value=0)

                hpp = st.number_input("Hours/part", value=s["hours_per_part"], min_value=0.0)

                hpr = st.number_input("Hours/regrind", value=s["hours_per_regrind"], min_value=0.0)

                rpt = st.number_input("Regrind time (hrs)", value=s["regrind_time"], min_value=0)

 

            if st.form_submit_button("Save"):

                st.session_state.settings[sel] = {

                    "lead": lead,

                    "total_re": total,

                    "recoat": recoat,

                    "hours_per_part": hpp,

                    "hours_per_regrind": hpr,

                    "regrind_time": rpt,

                    "parts_per_month": parts,

                    "min_stock": min_s

                }

                save_settings()

                st.success("Saved ✅")