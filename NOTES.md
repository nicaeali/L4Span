- pdu_session_setup_result pdu_session_manager_impl::setup_pdu_session(const e1ap_pdu_session_res_to_setup_item& session)
    - In this function, MARK is inserted between the SDAP and GTP-U. MARK represents the functionality of L4Span.

- drb_setup_result pdu_session_manager_impl::handle_drb_to_setup_item(pdu_session&                         new_session,
                                                                    const e1ap_drb_to_setup_item_ng_ran& drb_to_setup)
    - In this function, it installs the SDAP mapping and then creates and connects per-DRB PDCP and F1-U. In L4Span, it adds DRB ID in the MARK entity.
    - It also copies the QFI mapping in the L4Span, then connects the F1-U callback and sets the DL PDCP SN width

- pdu_session
    - This owns the MARK entity. 
    - There is one MARK per PDU session within a UE.

- mark.h holds the five-tuple-to-flow state and the per-DRB marking state.

** Follow one DL packet into the queue

- The goal is to read the QFI and identify the flow.
    - In the baseline, gtpu_tunnel_ngu_rx_impl::handle_pdu() reads the QFI from the N3 PDU Session Container and extracts the inner IP packet. 
    - In L4Span, gtpu_mark_adapter sends the packet and QFI to mark_entity_impl::handle_sdu(). MARK looks up the DRB and extracts the source/destination addresses and ports plus the transport protocol. The TCP and UDP branches record the five-tuple’s DRB. The flow-state helpers use last-seen timestamps to identify active classes on each DRB, with a one-second timeout checked on subsequent TCP/UDP arrivals. The class helper also counts already-CE packets as L4S for this bookkeeping; the marking branches use exact ECN values.

** Turn a report into the next marking probability

