# resistor-pipeline
module pipeline_reg_alt #(
    parameter DATA_WIDTH = 32
)(
    input  wire                  clk,
    input  wire                  rst_n,
    input  wire                  in_valid,
    output wire                  in_ready,
    input  wire [DATA_WIDTH-1:0] in_data,
    output wire                  out_valid,
    input  wire                  out_ready,
    output wire [DATA_WIDTH-1:0] out_data
);
    reg [DATA_WIDTH-1:0] buffer;
    reg                  full;
    assign in_ready  = ~full;    
    assign out_valid = full;       
    assign out_data  = buffer;
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            full <= 1'b0;
        end else begin
            if (in_valid && in_ready) begin
                buffer <= in_data;
                full   <= 1'b1;
            end
            if (out_valid && out_ready) begin
                full <= 1'b0;
            end
        end
    end
endmodule
